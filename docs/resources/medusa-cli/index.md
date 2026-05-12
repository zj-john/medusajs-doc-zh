# Medusa CLI

Medusa CLI 是一个命令行工具，用于管理 Medusa 应用。

## 安装

```bash
# 全局安装
npm install -g @medusajs/medusa-cli

# 或使用 npx
npx @medusajs/medusa-cli <command>
```

---

## 命令概览

### 应用管理

| 命令 | 描述 |
|------|------|
| `medusa new` | 创建新的 Medusa 应用 |
| `medusa dev` | 启动开发服务器 |
| `medusa build` | 构建生产版本 |
| `medusa start` | 启动生产服务器 |

### 数据库管理

| 命令 | 描述 |
|------|------|
| `medusa db:migrate` | 运行数据库迁移 |
| `medusa db:seed` | 初始化种子数据 |
| `medusa db:drop` | 删除数据库 |
| `medusa db:create` | 创建数据库 |

### 用户管理

| 命令 | 描述 |
|------|------|
| `medusa user:create` | 创建管理员用户 |
| `medusa user:delete` | 删除管理员用户 |

### 插件管理

| 命令 | 描述 |
|------|------|
| `medusa plugins:list` | 列出已安装的插件 |
| `medusa plugins:install` | 安装插件 |
| `medusa plugins:uninstall` | 卸载插件 |

---

## 常用命令

### 创建新应用

```bash
# 创建新的 Medusa 应用
medusa new my-medusa-app

# 使用特定模板
medusa new my-medusa-app --template https://github.com/medusajs/medusa-starter-default
```

### 启动开发服务器

```bash
# 启动开发服务器
medusa dev

# 指定端口
medusa dev --port 9000

# 启用调试模式
medusa dev --debug
```

### 数据库操作

```bash
# 运行迁移
medusa db:migrate

# 初始化种子数据
medusa db:seed

# 创建数据库
medusa db:create

# 删除数据库
medusa db:drop
```

### 用户管理

```bash
# 创建管理员用户
medusa user:create --email admin@example.com --password secure123

# 创建超级管理员
medusa user:create --email super@example.com --password secure123 --is_super_admin
```

### 插件管理

```bash
# 安装插件
medusa plugins:install @medusajs/plugin-tax

# 卸载插件
medusa plugins:uninstall @medusajs/plugin-tax

# 列出已安装的插件
medusa plugins:list
```

---

## 命令选项

### 全局选项

| 选项 | 描述 |
|------|------|
| `-h, --help` | 显示帮助信息 |
| `-v, --version` | 显示版本号 |
| `--config <path>` | 指定配置文件路径 |

### 开发服务器选项

| 选项 | 描述 |
|------|------|
| `--port <number>` | 指定端口号 |
| `--host <string>` | 指定主机地址 |
| `--debug` | 启用调试模式 |
| `--watch` | 启用文件监听 |

---

## 配置文件

### medusa-config.ts

```typescript
import { defineConfig } from "@medusajs/framework"

export default defineConfig({
  projectConfig: {
    databaseUrl: process.env.DATABASE_URL,
    databaseType: "postgres",
    storeCors: process.env.STORE_CORS,
    adminCors: process.env.ADMIN_CORS,
  },
})
```

---

## 环境变量

| 变量 | 描述 |
|------|------|
| `DATABASE_URL` | 数据库连接 URL |
| `STORE_CORS` | 商店前端 CORS 设置 |
| `ADMIN_CORS` | 管理后台 CORS 设置 |
| `JWT_SECRET` | JWT 密钥 |
| `COOKIE_SECRET` | Cookie 密钥 |

---

## 最佳实践

1. **使用环境变量**：将敏感配置存储在环境变量中
2. **定期备份**：定期备份数据库
3. **使用插件**：通过插件扩展功能
4. **开发环境**：使用开发服务器进行开发和测试
