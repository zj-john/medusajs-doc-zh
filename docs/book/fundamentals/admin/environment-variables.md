# 环境变量配置

在本章中，您将学习如何配置 Medusa 管理后台的环境变量。

## 环境变量概述

Medusa 管理后台支持多种环境变量来配置其行为。这些变量可以在 `.env` 文件中设置。

## 常用环境变量

### 基础配置

| 变量 | 描述 | 默认值 |
|------|------|--------|
| `NODE_ENV` | 运行环境 | `development` |
| `PORT` | 服务端口 | `9000` |
| `HOST` | 服务主机 | `0.0.0.0` |

### API 配置

| 变量 | 描述 | 默认值 |
|------|------|--------|
| `MEDUSA_BACKEND_URL` | 后端 API 地址 | `http://localhost:9000` |
| `MEDUSA_ADMIN_CORS` | 管理后台 CORS | `*` |

### 认证配置

| 变量 | 描述 | 默认值 |
|------|------|--------|
| `JWT_SECRET` | JWT 密钥 | - |
| `COOKIE_SECRET` | Cookie 密钥 | - |

### 开发配置

| 变量 | 描述 | 默认值 |
|------|------|--------|
| `MEDUSA_ADMIN_AUTO_RELOAD` | 自动重载 | `true` |
| `MEDUSA_ADMIN_DEBUG` | 调试模式 | `false` |

---

## 设置环境变量

### 创建 .env 文件

```bash
# .env
NODE_ENV=development
PORT=9000
MEDUSA_BACKEND_URL=http://localhost:9000
JWT_SECRET=your-secret-key
COOKIE_SECRET=your-cookie-secret
```

### 在配置文件中使用

```ts
// medusa-config.ts
import { defineConfig } from "@medusajs/framework"

export default defineConfig({
  admin: {
    backendUrl: process.env.MEDUSA_BACKEND_URL,
  },
})
```

---

## 环境特定配置

您可以为不同环境创建不同的配置文件：

- `.env` - 默认配置
- `.env.development` - 开发环境
- `.env.production` - 生产环境
- `.env.test` - 测试环境

### 加载环境配置

```ts
import { loadEnv } from "@medusajs/framework/utils"

loadEnv(process.env.NODE_ENV || "development", process.cwd())
```

---

## CORS 配置

### 开发环境

```bash
MEDUSA_ADMIN_CORS=http://localhost:8000,http://localhost:3000
```

### 生产环境

```bash
MEDUSA_ADMIN_CORS=https://your-storefront.com
```

---

## 安全配置

### HTTPS 配置

```bash
MEDUSA_ADMIN_HTTPS=true
MEDUSA_ADMIN_SSL_KEY=/path/to/key.pem
MEDUSA_ADMIN_SSL_CERT=/path/to/cert.pem
```

### 安全头

```bash
MEDUSA_ADMIN_SECURITY_HEADERS=true
MEDUSA_ADMIN_HSTS=true
MEDUSA_ADMIN_CSP=true
```

---

## 性能配置

### 压缩配置

```bash
MEDUSA_ADMIN_COMPRESSION=true
MEDUSA_ADMIN_GZIP=true
```

### 缓存配置

```bash
MEDUSA_ADMIN_CACHE=true
MEDUSA_ADMIN_CACHE_TTL=3600
```

---

## 日志配置

```bash
MEDUSA_ADMIN_LOG_LEVEL=info
MEDUSA_ADMIN_LOG_FORMAT=json
MEDUSA_ADMIN_LOG_FILE=/path/to/logs/admin.log
```

---

## 示例配置

```bash
# .env.production
NODE_ENV=production
PORT=9000
MEDUSA_BACKEND_URL=https://api.your-store.com
MEDUSA_ADMIN_CORS=https://your-storefront.com
JWT_SECRET=your-production-secret
COOKIE_SECRET=your-production-cookie-secret
MEDUSA_ADMIN_HTTPS=true
MEDUSA_ADMIN_SECURITY_HEADERS=true
MEDUSA_ADMIN_COMPRESSION=true
MEDUSA_ADMIN_LOG_LEVEL=warn
```

---

## 最佳实践

### 敏感信息
- 不要将密钥提交到版本控制
- 使用密钥管理服务
- 在生产环境中使用强密钥

### 配置管理
- 使用环境变量管理配置
- 为不同环境创建配置文件
- 文档化所有配置选项

### 安全性
- 限制 CORS 来源
- 启用 HTTPS
- 配置安全头

---

## 下一步

了解如何配置管理后台的约束和限制。
