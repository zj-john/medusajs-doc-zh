# 故障排除指南

在本节文档中，您将找到常见问题的解决方案和故障排除技巧。

## 常见问题分类

### 安装问题
- Node.js 版本问题
- 依赖安装失败
- 数据库连接问题

### 运行问题
- 服务启动失败
- API 响应错误
- 工作流执行失败

### 数据问题
- 数据同步问题
- 数据库查询错误
- 数据迁移失败

### 集成问题
- 支付网关集成
- 第三方服务集成
- Webhook 配置问题

---

## 安装问题

### Node.js 版本不兼容

**问题**：安装或运行时出现 Node.js 版本错误。

**解决方案**：
```bash
# 检查 Node.js 版本
node --version

# 使用 nvm 切换版本
nvm use 20

# 或使用指定版本运行
npx -p node@20 medusa dev
```

### 依赖安装失败

**问题**：`npm install` 或 `yarn install` 失败。

**解决方案**：
```bash
# 清除缓存
npm cache clean --force

# 删除 node_modules 和 lock 文件
rm -rf node_modules package-lock.json

# 重新安装
npm install

# 如果使用 pnpm
pnpm install
```

### 数据库连接失败

**问题**：无法连接到 PostgreSQL 数据库。

**解决方案**：
```bash
# 检查数据库服务状态
ps aux | grep postgres

# 启动数据库服务
brew services start postgresql@15

# 验证连接
psql -h localhost -U medusa -d medusa_development
```

---

## 运行问题

### 服务启动失败

**问题**：`medusa dev` 命令失败。

**解决方案**：
```bash
# 检查端口占用
lsof -ti:9000 | xargs -kill -9 2>/dev/null

# 检查日志
tail -f logs/medusa.log

# 验证配置
cat medusa-config.ts
```

### API 响应错误

**问题**：API 请求返回错误。

**解决方案**：
```bash
# 查看 API 日志
medusa logs api

# 检查 API 路由
curl -v http://localhost:9000/api/products

# 验证认证
curl -H "Authorization: Bearer <token>" http://localhost:9000/api/admin/products
```

### 工作流执行失败

**问题**：工作流执行时出现错误。

**解决方案**：
```typescript
// 在工作流中添加日志
const myStep = createStep(
  "my-step",
  async (input, { container }) => {
    const logger = container.resolve("logger")
    logger.info("Executing my step", { input })
    
    try {
      // 业务逻辑
    } catch (error) {
      logger.error("Step failed", { error })
      throw error
    }
  }
)
```

---

## 数据问题

### 数据同步问题

**问题**：数据不同步或不一致。

**解决方案**：
```bash
# 运行数据库迁移
medusa migrations:run

# 重新生成类型
medusa build

# 清理缓存
rm -rf .medusa
```

### 数据库查询错误

**问题**：数据库查询返回错误。

**解决方案**：
```typescript
// 使用查询构建器
const result = await connection
  .createQueryBuilder()
  .select("product")
  .from(Product, "product")
  .where("product.id = :id", { id })
  .getOne()
```

---

## 集成问题

### 支付网关集成失败

**问题**：无法连接到支付网关。

**解决方案**：
```typescript
// 验证支付配置
const paymentService = container.resolve(Modules.PAYMENT)
const providers = await paymentService.listPaymentProviders()

// 检查配置
console.log(process.env.STRIPE_API_KEY)
```

### Webhook 配置问题

**问题**：Webhook 无法接收事件。

**解决方案**：
```bash
# 使用 ngrok 暴露本地服务
ngrok http 9000

# 配置 webhook URL
# 在支付网关后台设置: https://<ngrok-id>.ngrok.io/webhooks
```

---

## 调试技巧

### 启用调试模式

```typescript
// medusa-config.ts
export default defineConfig({
  logger: {
    level: "debug",
  },
})
```

### 使用调试器

```bash
# 使用 Node.js 调试器
node --inspect node_modules/@medusajs/framework/dist/cli/commands/dev.js

# 在 VS Code 中设置断点
```

### 查看日志

```bash
# 查看所有日志
medusa logs

# 查看特定服务日志
medusa logs api

# 实时查看日志
tail -f logs/medusa.log
```

---

## 支持资源

- [GitHub Issues](https://github.com/medusajs/medusa/issues)
- [Discord 社区](https://discord.gg/medusajs)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/medusa)
- [官方文档](https://docs.medusajs.com)

---

## 下一步

如果您遇到问题，请先查看日志和错误消息，然后参考上述解决方案。如果问题仍然存在，请联系支持团队。
