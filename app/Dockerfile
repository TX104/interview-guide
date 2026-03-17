# ==============================================================================
# 第一阶段：构建环境 (Builder Stage)
# 作用：使用包含 JDK 和 Maven 的完整镜像来编译源代码
# ==============================================================================
FROM maven:3.9.9-eclipse-temurin-21 AS builder
WORKDIR /workspace

# 1. 优先复制 Maven 构建配置文件
# 技巧：利用 Docker 缓存层机制。
COPY pom.xml ./
COPY app/pom.xml app/

# 2. 预下载依赖 (Dependency Resolution)
RUN mvn -pl app -am dependency:go-offline -DskipTests

# 3. 复制源代码
COPY . .

# 4. 执行构建
# -pl app -am -> 构建 app 模块及其必要依赖模块
# -DskipTests -> 跳过单元测试（加快构建速度）
RUN mvn -pl app -am clean package -DskipTests

# ==============================================================================
# 第二阶段：运行环境 (Runtime Stage)
# 作用：使用轻量级的 JRE 镜像来运行编译好的 JAR 包
# ==============================================================================
FROM eclipse-temurin:21-jre
WORKDIR /app

# 从第一阶段 (builder) 中复制生成的 JAR 文件到当前镜像
COPY --from=builder /workspace/app/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
