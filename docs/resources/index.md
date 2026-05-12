# 资源文档

在本节文档中，您将找到各种资源和工具，帮助您更好地使用 Medusa。

## 资源分类

### 商业模块
- [产品模块](commerce-modules/product.md)：产品管理功能
- [订单模块](commerce-modules/order.md)：订单管理功能
- [购物车模块](commerce-modules/cart.md)：购物车管理功能
- [支付模块](commerce-modules/payment.md)：支付处理功能
- [定价模块](commerce-modules/pricing.md)：价格管理功能
- [客户模块](commerce-modules/customer.md)：客户管理功能
- [区域模块](commerce-modules/region.md)：区域管理功能
- [忠诚度模块](commerce-modules/loyalty.md)：忠诚度计划功能

### 解决方案
- [B2B 电商](recipes/b2b.md)：企业级电商解决方案
- [B2C 电商](recipes/ecommerce.md)：消费者电商解决方案
- [订阅服务](recipes/subscriptions.md)：订阅模式解决方案
- [市场平台](recipes/marketplace.md)：多供应商市场解决方案

### 工具
- [Medusa CLI](medusa-cli/index.md)：命令行工具
- [调试指南](troubleshooting/index.md)：故障排除指南
- [支付问题](troubleshooting/payment.md)：支付故障排除

---

## 快速入门

### 1. 安装 Medusa

```bash
# 创建新应用
npx @medusajs/medusa-cli new my-medusa-app

# 进入项目目录
cd my-medusa-app

# 安装依赖
npm install
```

### 2. 配置数据库

```bash
# 创建数据库
createdb medusa_development

# 配置环境变量
echo "DATABASE_URL=postgres://localhost/medusa_development" > .env
```

### 3. 启动开发服务器

```bash
# 运行迁移
npx @medusajs/medusa-cli db:migrate

# 初始化种子数据
npx @medusajs/medusa-cli db:seed

# 启动开发服务器
npx @medusajs/medusa-cli dev
```

### 4. 创建管理员用户

```bash
npx @medusajs/medusa-cli user:create \
  --email admin@example.com \
  --password secure123
```

---

## 开发资源

### API 参考

- [REST API](/api)：REST API 文档
- [GraphQL API](/api/graphql)：GraphQL API 文档
- [SDK 参考](/api/sdk)：SDK 文档

### 开发者指南

- [模块开发](!docs!/learn/fundamentals/modules)：创建自定义模块
- [工作流开发](!docs!/learn/fundamentals/workflows)：创建工作流
- [API 路由](!docs!/learn/fundamentals/api-routes)：创建自定义 API 路由

### 集成指南

- [支付集成](!docs!/resources/commerce-modules/payment)：集成支付网关
- [配送集成](!docs!/resources/commerce-modules/fulfillment)：集成分送服务
- [ERP 集成](!docs!/resources/recipes/erp)：集成 ERP 系统

---

## 社区资源

- [GitHub](https://github.com/medusajs/medusa)：源代码仓库
- [Discord](https://discord.gg/medusajs)：社区讨论
- [Stack Overflow](https://stackoverflow.com/questions/tagged/medusa)：问答平台
- [博客](https://medusajs.com/blog)：技术博客

---

## 下一步

根据您的需求，选择相应的资源开始学习和开发。
