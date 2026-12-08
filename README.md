# HMDP-Pro-Max

## 1. 项目简介

基于 Spring Boot 的本地生活服务后端，提供商铺查询、探店社交和优惠券秒杀。项目围绕两类工程问题展开：如何降低商铺热点读请求的回源成本，以及如何让秒杀受理、异步落库、超时关闭与库存回补在重复消息和部分失败下保持可追踪。

## 2. 系统架构

```mermaid
flowchart TD
    Client["HTTP 客户端"] --> Gateway["可选 OpenResty"]
    Gateway --> API["Spring MVC 与登录拦截器"]
    API --> Shop["商铺服务"]
    API --> Order["秒杀与订单服务"]
    API --> Social["博客、点赞、关注与评论"]
    Shop --> Caffeine["Caffeine"]
    Shop --> Redis["Redis"]
    Order --> Redis
    Order --> MQ["RocketMQ"]
    MQ --> Consumer["订单消费者"]
    Consumer --> Redis
    Consumer --> SQL["MySQL"]
    Shop --> SQL
    Social --> SQL
    Social --> Redis
    Job["订单与库存对账"] --> Redis
    Job --> SQL
```

## 3. 核心功能

| 功能 | 实现 |
| --- | --- |
| 注册与登录 | 手机号校验后生成验证码并写入带 TTL 的 Redis Key。登录成功后自动注册新用户，并写入 Redis Token Hash，由拦截器加载会话。 |
| 商铺查询 | Caffeine 与 Redis 组成应用缓存。缓存工具包含空值缓存、互斥重建与逻辑过期实现。地理查询使用 Redis GEO。 |
| 点评与社交 | 支持博客、点赞、关注、关注 Feed、评论发布与修改。评论隐藏及计数更新由评论服务处理。 |
| 秒杀 | Redis Lua、RocketMQ 和 MySQL 组成异步入口。保留 Mode A、Mode B 两条实际源码路径。 |
| 订单 | 消费者检查重复并在事务中持久化。超时消息触发关单，关单回补与库存对账负责后续收敛。 |

## 4. 秒杀处理流程

```mermaid
flowchart TD
    Req["秒杀请求"] --> Mode{"seckill.mode"}
    Mode -->|A| Half["事务半消息"]
    Half --> Lua["Lua 预扣与事务标记"]
    Lua --> Decision["提交、回滚或 Broker 回查"]
    Decision -->|提交| Consume["订单消费者"]
    Mode -->|B| Queue["普通创建消息"]
    Queue --> Consume
    Consume --> Lock["Redisson 用户锁与幂等判断"]
    Lock --> DB["MySQL 订单与库存"]
    DB --> Delay["延迟取消消息"]
    Delay --> Close["超时关单与 Redis 回补"]
    Jobs["定时对账"] --> Close
```

- **Mode A** 为根项目默认路径。发送事务半消息后由本地事务回调执行 Lua，原子处理库存与一人一单记录并写事务标记。Lua 拒绝时回滚。Broker 回查 Redis 标记，回查异常返回未知状态。
- **Mode B** 在入口进行限流与入队，由消费端继续做订单校验、库存处理和持久化。
- **消费者与对账** 用 Redisson 用户锁围住订单创建流程，配合 MySQL 唯一键、条件状态更新和幂等判断。定时任务处理超时未付、待回补库存、缺失库存和订单，并由延迟消费处理正常关单路径。

## 5. 缓存与一致性

`MultiLevelCacheService` 管理 Caffeine 和 Redis 读缓存，商铺写入后驱逐应用缓存。配置可选 Canal 消费源。在启用 OpenResty 时，网关自身还有独立的共享字典缓存和秒杀全局令牌桶。共享字典与应用缓存使用各自的过期与失效机制，部署时仍需考虑多实例传播与网关缓存的陈旧窗口。

## 6. 技术栈

Java 8、Spring Boot 2.3.12.RELEASE、Maven、MyBatis-Plus、MySQL、Redis/Lettuce、Redisson、Caffeine、RocketMQ 4.9.7，另有可选 OpenResty Lua 和 Canal 消费入口。

## 7. 目录

| 路径 | 职责 |
| --- | --- |
| `src/main/java/com/hmdp/controller` | HTTP 入口 |
| `service/impl`、`config`、`utils` | 业务服务、配置、缓存与拦截器 |
| `mq`、`task` | 消息生产消费、事务回查、定时补偿 |
| `src/main/resources/db` | 空库 Schema 和历史回补字段迁移 |
| `src/main/resources` | Redis Lua、MyBatis 映射、可选网关配置 |
| `docker-compose.yml` | MySQL、Redis、RocketMQ 本地基础设施模板 |

## 8. 环境与启动

需要 JDK 8、Maven 3.x、MySQL、Redis 和 RocketMQ。可用 Compose 启动本地依赖，再从 PowerShell 启动 Spring Boot。详细变量、建表方式和外部依赖见 [ENVIRONMENT.md](ENVIRONMENT.md)。

```powershell
mvn -DskipTests spring-boot:run
```

## 9. 当前实现边界

本仓内容以原始根目录为准。另有部署副本中的 V2.1 实验源码和独立运行状态，未合并到此版本。根版本的 OTP 只在开发日志输出，未接入真实短信服务。订单支付接口用于内部状态流转，需另行接入支付服务才能承担真实交易。空库只创建 Schema，需要自行准备供演示的合成商铺与优惠券。此轮仅做静态整理。

## 10. 后续优化

为网关与多实例缓存驱逐建立一致性约定。将验证码发送抽象为可配置渠道。将补偿任务运行状态与消息重试、死信指标统一到运维视图。

