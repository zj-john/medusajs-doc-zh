# 自定义开发概述

在本章中，您将学习如何自定义和扩展 Medusa 应用。

## 自定义开发概述

Medusa 提供了多种方式来自定义和扩展应用功能，包括创建自定义模块、工作流、API 路由等。

## 自定义开发路径

### 1. API 路由
创建自定义 API 端点来处理特定业务逻辑。

### 2. 工作流
使用工作流系统实现复杂的业务流程。

### 3. 模块
创建可重用的功能模块。

### 4. 管理后台自定义
扩展管理后台的 UI 组件和页面。

### 5. 事件订阅者
监听和响应应用事件。

---

## 自定义功能示例

### 创建品牌功能

```ts
// 1. 创建模块
export default Module("brand", {
  services: [BrandService],
  routes: [...]
})

// 2. 创建 API 路由
export async function POST(req: MedusaRequest, res: MedusaResponse) {
  const brandService = req.scope.resolve("brandService")
  const brand = await brandService.create(req.body)
  res.json({ brand })
}

// 3. 创建工作流
export const brandWorkflow = createWorkflow("brand-workflow", (input) => {
  const brand = createBrandStep(input)
  updateProductStep({ brand })
  return brand
})

// 4. 创建管理后台 Widget
export const config = defineWidgetConfig({
  zone: "product.details.after"
})
```

---

## 开发工具

### CLI 工具

```bash
# 创建新模块
medusa generate module brand

# 创建新工作流
medusa generate workflow order-processing

# 创建新 API 路由
medusa generate api brands

# 创建管理后台 Widget
medusa generate widget brand-widget
```

### 代码生成

```bash
# 生成类型定义
medusa build

# 生成数据库迁移
medusa migrations:generate

# 运行数据库迁移
medusa migrations:run
```

---

## 开发最佳实践

### 代码组织
- 按功能组织代码
- 使用清晰的命名约定
- 保持模块独立性

### 测试
- 编写单元测试
- 进行集成测试
- 使用 E2E 测试验证功能

### 性能优化
- 使用缓存策略
- 优化数据库查询
- 实现异步处理

---

## 下一步

了解如何创建自定义功能的详细步骤。
