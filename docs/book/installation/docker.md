# 使用 Docker 安装 Medusa

在本章中，您将学习如何使用 Docker 安装和运行 Medusa 应用。

## 前提条件

确保您的系统上安装了以下工具：

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

---

## 使用 Docker Compose 安装

Medusa 提供了一个官方的 Docker Compose 配置，可让您快速启动和运行 Medusa 应用。

### 步骤 1：创建项目目录

创建一个新目录来存放您的 Medusa 项目：

```bash
mkdir my-medusa-store
cd my-medusa-store
```

### 步骤 2：创建 docker-compose.yml 文件

创建一个 `docker-compose.yml` 文件，内容如下：

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: medusa
      POSTGRES_PASSWORD: medusa
      POSTGRES_DB: medusa
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U medusa"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  medusa:
    image: medusajs/medusa:latest
    ports:
      - "9000:9000"
    environment:
      DATABASE_URL: postgres://medusa:medusa@postgres:5432/medusa
      REDIS_URL: redis://redis:6379
      NODE_ENV: development
      JWT_SECRET: supersecret
      COOKIE_SECRET: supersecret
      STORE_CORS: "*"
      ADMIN_CORS: "*"
      AUTH_CORS: "*"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./src:/app/src
      - ./medusa-config.ts:/app/medusa-config.ts

volumes:
  postgres_data:
  redis_data:
```

### 步骤 3：启动服务

运行以下命令启动所有服务：

```bash
docker-compose up -d
```

这将启动 PostgreSQL 数据库、Redis 和 Medusa 应用。

### 步骤 4：创建管理员用户

Medusa 应用启动后，您需要创建一个管理员用户：

```bash
docker-compose exec medusa medusa user -e admin@medusajs.com -p supersecret
```

将 `admin@medusajs.com` 和 `supersecret` 替换为您喜欢的电子邮件和密码。

### 步骤 5：访问应用

Medusa 应用现在运行在 `http://localhost:9000`，管理后台运行在 `http://localhost:9000/app`。

---

## 自定义开发

### 添加自定义代码

您可以通过在项目目录中创建 `src` 目录来添加自定义代码：

```bash
mkdir -p src/api src/modules src/workflows
```

这些目录中的代码将被挂载到 Docker 容器中，您可以开发自定义功能。

### 热重载

Docker Compose 配置中已经包含了卷挂载，因此对 `src` 目录的更改将自动重新加载应用。

---

## 生产环境部署

对于生产环境，您应该：

1. 使用环境变量替换敏感配置（如 JWT_SECRET、COOKIE_SECRET）
2. 配置适当的 CORS 设置
3. 使用反向代理（如 Nginx）来处理 SSL 终止
4. 考虑使用 Docker Swarm 或 Kubernetes 进行容器编排

---

## 故障排除

### 数据库连接问题

确保 PostgreSQL 服务已完全启动，然后再启动 Medusa 应用。您可以使用以下命令检查服务状态：

```bash
docker-compose ps
```

### 端口冲突

如果端口 `9000`、`5432` 或 `6379` 已被占用，您可以在 `docker-compose.yml` 中修改端口映射。

### 日志查看

您可以使用以下命令查看 Medusa 应用的日志：

```bash
docker-compose logs medusa
```

---

## 更多资源

- [Medusa Docker 镜像](https://hub.docker.com/r/medusajs/medusa)
- [Docker Compose 文档](https://docs.docker.com/compose/)
- [Medusa 配置参考](../configurations/medusa-config.md)
