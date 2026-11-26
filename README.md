# LocalLife — 本地生活点评与优惠券平台

本仓库用于记录黑马点评项目的源码学习、环境配置、问题排查和后续改造。基于已有代码整理，保留原作者注释；已有功能不代表由本人从零开发。

## 当前范围与状态

包含 78 个后端主源码 Java 文件、10 张业务表的初始化 SQL，以及缓存、限流和秒杀相关 Lua 脚本。没有配套网页前端、Nginx 配置和原课程图片。

当前代码是学习基线，Kafka 下单消费链路尚未完成，不能用于实际交易。没有本项目的端到端运行或压测结果。功能状态和验证结果见 [本地检查与待修复项](manual/本地检查与待修复项.md)。

2026-11-26 已在 JDK 21.0.9、Maven 3.9.16 下完成 `mvn -DskipTests package`，编译与 JAR 打包成功；测试方法未执行。

## 代码来源

基线来自黑马点评相关学习资料。下载目录中的原 Git 远程为 [yueruf/yueruf-hmdp](https://gitee.com/yueruf/yueruf-hmdp)，检查时最新提交为 `ae46118`。本仓库按收到的工作区文件整理，不声称工作区与该提交完全相同。

另有 CityHub 版本用于本地对照，未合入其 RocketMQ 实现、README 经历和压测数据。本基线中未发现 LICENSE，暂不新增开源许可声明；仓库建议先设为私有。详见 [来源与本次修改](manual/来源与本次修改.md)。

## 技术栈

按当前 `pom.xml`：Spring Boot 2.3.12.RELEASE、MyBatis-Plus 3.4.3、MySQL Connector/J 5.1.47、Spring Data Redis 2.6.2、Lettuce 6.1.6.RELEASE、Redisson 3.13.6、Spring Kafka 2.9.13、Kafka Clients 2.6.0、Caffeine、Hutool。

这些是源码声明版本，不是中间件运行版本。原工程混用了不同代 Spring 依赖，编译成功不能证明运行兼容，后续需要统一依赖并验证启动。

## 本地配置

在项目根目录操作。将 `config/application-local.yaml.example` 复制为 `config/application-local.yaml`，填写自己的本地 MySQL、Redis 连接信息；真实配置不提交。

也可以使用 `DB_URL`、`DB_USERNAME`、`DB_PASSWORD`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`REDIS_DATABASE` 等环境变量。配置模板是可提交的占位示例，不包含真实密码。

数据库默认名为 `local_life`。先建立独立的学习数据库，再导入 `src/main/resources/db/hmdp.sql`。SQL 会删除并重建同名表，只向独立学习数据库导入。数据为少量虚构商户、分类和普通券，没有预置用户和原课程点评正文。

## 构建与后续启动

```powershell
mvn -DskipTests package
```

输出：`target/local-life-0.0.1-SNAPSHOT.jar`。Lombok 固定为 1.18.42，以支持本机 JDK 21 的编译；源码目标版本仍为 Java 8。

准备好依赖与本地连接信息后，启动命令为：

```powershell
java -jar target/local-life-0.0.1-SNAPSHOT.jar --spring.profiles.active=local
```

从项目根目录启动，Spring 才能读取根目录下 `config/` 中的本地配置。本命令供后续验证使用，尚未证实这个旧工程在当前环境能正常启动。默认监听 `127.0.0.1:8081`。

课程测试会连接真实中间件，其中有生成大量 ID、写入 HyperLogLog 和重建缓存的实验。不要把默认的 `mvn test` 当作无副作用检查。详细步骤见 [本地运行与学习指南](docs/本地运行与学习指南.md)。

## 本次整理

- 展示名为 LocalLife，Maven 与 Spring 应用名为 `local-life`，保留 `com.hmdp` 包名和原接口。
- 数据库密码通过环境变量或本地配置提供。
- Redisson 与 Spring Redis 共用主机、端口、密码和数据库配置。
- 上传路径通过 `IMAGE_UPLOAD_DIR` 指定，默认使用项目根目录下的 `uploads/`。
- 增加 Git 忽略规则和来源、运行、问题说明；SQL 样例替换为虚构演示记录。

后续学习记录按“问题 → 代码位置 → 修改方案 → 实际验证 → 限制”填写。未执行的方案和他人的测试数字不写作个人成果。
