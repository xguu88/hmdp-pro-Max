# HMDP-Pro 环境说明

## 版本与依赖

- Maven `pom.xml` 设定 Java 8 与 Spring Boot 2.3.12.RELEASE。使用 JDK 8、Maven 3.x。
- 原始 Compose 指定 MySQL 5.7、Redis 6.2、RocketMQ 4.9.7。应用原生接入使用 MySQL Connector/J 5.1.47、Spring Data Redis 2.6.2、Lettuce 6.1.6.RELEASE、Redisson 3.13.6、Caffeine 2.9.3。
- Java 可在 Windows 或 Linux 环境运行。Compose 需要 Docker；OpenResty 和 Canal 按需部署。

## 本地启动

将 `.env.example` 复制为 `.env`，填写自用的 `HMDP_MYSQL_PASSWORD`。Compose 会读取根目录的 `.env`，Java 从当前进程环境读取配置。

```powershell
docker compose up -d
$env:HMDP_MYSQL_PASSWORD = Read-Host "请输入与 Compose 相同的本地 MySQL 密码"
mvn -DskipTests spring-boot:run
```

首次创建 Compose MySQL 卷时会建立 `hmdp_dev` 并执行 `src/main/resources/db/hmdp-dev-schema.sql`。对独立 MySQL 先创建同名数据库再导入该 Schema。已有库应根据结构核对迁移文件用途，首次初始化使用 Schema 即可。保留的 Schema 含订单唯一键、状态和库存回补字段。

| 变量 | 默认及用途 |
| --- | --- |
| `HMDP_PORT` | 8081 |
| `HMDP_MYSQL_URL`、`HMDP_MYSQL_USER`、`HMDP_MYSQL_PASSWORD` | 默认本机 3306、`hmdp_dev`、root。Compose 密码需自行设置。 |
| `HMDP_REDIS_HOST`、`HMDP_REDIS_PORT`、`HMDP_REDIS_DB`、`HMDP_REDIS_PASSWORD` | 默认 127.0.0.1:6379、DB 0，独立 Redis 有认证时填写密码。 |
| `HMDP_ROCKETMQ_NAMESRV` | 127.0.0.1:9876；跨主机部署需将 Broker 广播地址改为应用可达地址。 |
| `HMDP_SECKILL_MODE` | A 或 B，默认 A。 |
| `HMDP_CANAL_ENABLED` | 默认 false。接通对应 Binlog 事件和 MQ Topic 后才使用。 |
| `HMDP_UPLOAD_DIR` | 默认项目当前工作目录下的 `uploads`，可为其他应用可写目录。 |

默认网关样例将请求代理至本机 8081。需要部署 OpenResty 时，将 Lua 模块放入可读模块路径，并按网关部署修改该运行路径。验证码日志仅适用于本地开发。本文是启动说明，本次未安装项目依赖、启动组件或执行测试。

