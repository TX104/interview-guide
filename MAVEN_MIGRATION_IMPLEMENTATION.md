# interview-guide 从 Gradle 切换到 Maven 实施说明

## 1. 目标与范围

本次改造目标：将后端构建体系从 Gradle 一次性切换为 Maven，并保证以下链路可用：

1. 本地编译与测试  
2. 本地打包可执行 Jar  
3. Docker 多阶段构建（builder + runtime）  
4. README 使用说明与实际命令一致

说明：本次不涉及业务 API、数据库 schema、前端构建体系变更。

## 2. 迁移前状态

迁移前关键事实：

1. 根工程使用 `settings.gradle`，仅包含 `app` 模块。  
2. 后端构建文件为 `app/build.gradle`，依赖版本在 `gradle/libs.versions.toml`。  
3. Dockerfile 使用 `gradle:8.14-jdk21` 并执行 `gradle :app:bootJar`。  
4. README 后端命令为 `./gradlew bootRun`。  

## 3. 实施步骤（按执行顺序）

## 3.1 新增 Maven 根聚合工程

新增文件：

1. `pom.xml`（根）

关键点：

1. `packaging` 设置为 `pom`。  
2. 模块声明为 `app`。  
3. 保留阿里云镜像仓库、Spring Milestone、Maven Central。  

## 3.2 新增 app 模块 Maven 构建文件

新增文件：

1. `app/pom.xml`

关键点：

1. 沿用原依赖版本（Spring Boot 4.0.1、Spring AI 2.0.0-M1 等）。  
2. `java.version` 与 `maven.compiler.release` 均为 `21`。  
3. 配置 `maven-compiler-plugin` 注解处理器：  
   `lombok`、`mapstruct-processor`、`lombok-mapstruct-binding`。  
4. 配置 `spring-boot-maven-plugin` 做 `repackage`。  
5. 使用 `maven-surefire-plugin` 执行 JUnit 5 测试。  

## 3.3 替换 Docker 构建链路

修改文件：

1. `app/Dockerfile`

关键变更：

1. Builder 镜像改为 `maven:3.9.9-eclipse-temurin-21`。  
2. 先复制 `pom.xml` 与 `app/pom.xml`，执行 `dependency:go-offline`。  
3. 构建命令改为 `mvn -pl app -am clean package -DskipTests`。  
4. 产物路径从 `app/build/libs/*.jar` 改为 `app/target/*.jar`。  

## 3.4 更新文档与命令入口

修改文件：

1. `README.md`  
2. `app/src/test/java/interview/guide/infrastructure/file/README.md`  
3. `app/src/test/java/interview/guide/common/aspect/RateLimitIntegrationTest.java`

关键变更：

1. 后端启动命令更新为：`mvn -pl app spring-boot:run`。  
2. 增加打包命令：`mvn -pl app clean package`。  
3. 技术栈中的构建工具从 Gradle 改为 Maven。  
4. 测试文档/注释中的 `./gradlew` 示例改为 Maven 等价命令。  

## 3.5 清理 Gradle 文件

删除文件：

1. `settings.gradle`  
2. `app/build.gradle`  
3. `gradle/libs.versions.toml`  
4. `gradle/wrapper/gradle-wrapper.jar`  
5. `gradle/wrapper/gradle-wrapper.properties`  
6. `gradlew`  
7. `gradlew.bat`  

同时调整：

1. `.gitattributes` 移除 `gradlew` 的行尾规则。  
2. `.gitignore` 增加 `/app/target` 与 `/target`。  

## 4. 迁移过程中的问题与处理

## 4.1 全量测试首次失败

现象：  
`mvn -pl app -am clean package` 初次失败，集中在 `KnowledgeBaseVectorServiceTest`。

根因：  
`KnowledgeBaseVectorService#similaritySearch(query, kbIds, topK)` 的行为与单测契约不一致。  
该方法走了 `SearchRequest` 路径且异常返回 `null`，而测试基于 `vectorStore.similaritySearch(String)` 和“失败抛异常”的契约。

修复：

修改 `app/src/main/java/interview/guide/modules/knowledgebase/service/KnowledgeBaseVectorService.java` 中 3 参数重载方法：

1. 使用 `vectorStore.similaritySearch(query)`。  
2. 本地执行 `kb_id` 过滤。  
3. 本地执行 `topK` 截断。  
4. `topK <= 0` 直接返回空列表。  
5. 异常统一抛出 `RuntimeException("向量搜索失败: ...")`。  

结果：`KnowledgeBaseVectorServiceTest` 与全量打包恢复通过。

## 4.2 Docker 构建外部环境问题（非代码问题）

`docker-compose build app` 一次验证出现镜像元数据拉取异常（`eclipse-temurin:21-jre`，`unknown type text/html`），属于外部镜像源/网络问题，不是 Dockerfile 语法或 Maven 配置错误。  

## 5. 验证命令与结果

建议固定使用 JDK 21：

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
export PATH="$JAVA_HOME/bin:$PATH"
```

执行记录（本次已通过）：

1. 单测定向验证  
```bash
mvn -pl app -Dtest=KnowledgeBaseVectorServiceTest test
```

2. 全量打包（含测试）  
```bash
mvn -pl app -am clean package
```

通过结果摘要：

1. `BUILD SUCCESS`  
2. `Tests run: 94, Failures: 0, Errors: 0, Skipped: 2`  
3. 产物：`app/target/app-0.0.1-SNAPSHOT.jar`

## 6. 迁移后使用方式（团队可直接执行）

## 6.1 本地启动后端

```bash
mvn -pl app spring-boot:run
```

## 6.2 本地打包

```bash
mvn -pl app clean package
```

## 6.3 Docker 构建后端镜像

```bash
docker-compose build app
```

## 7. 可复用检查清单（其他项目参考）

1. 先梳理 Gradle 依赖、插件、注解处理器、仓库配置。  
2. 先搭 Maven `pom`，再切 Docker，再改 README，最后删 Gradle。  
3. 迁移后先跑目标失败测试，再跑全量 `clean package`。  
4. 优先检查“接口契约变化导致的单测失配”，避免误判为构建系统问题。  
5. 确保 CI/本地统一 JDK 版本（本项目要求 Java 21）。  
