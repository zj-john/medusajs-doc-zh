# HTTP 方法

在本章中，您将学习如何在 Medusa API 路由中使用不同的 HTTP 方法。

## 支持的 HTTP 方法

Medusa 支持以下 HTTP 方法：

| 方法 | 用途 | 示例 |
|------|------|------|
| `GET` | 获取资源 | 获取产品列表 |
| `POST` | 创建资源 | 创建新订单 |
| `PUT` | 更新资源 | 更新产品信息 |
| `PATCH` | 部分更新 | 更新产品价格 |
| `DELETE` | 删除资源 | 删除产品 |

---

## GET 请求

### 获取列表

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const { limit = 10, offset = 0 } = req.query
  
  const products = await productService.list(
    {},
    { limit: Number(limit), offset: Number(offset) }
  )
  
  res.json({ products })
}
```

### 获取单个资源

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const { id } = req.params
  
  const product = await productService.retrieve(id)
  
  res.json({ product })
}
```

---

## POST 请求

### 创建资源

```ts
export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const { name, price } = req.body
  
  const product = await productService.create({
    title: name,
    variants: [{
      price: Number(price)
    }]
  })
  
  res.status(201).json({ product })
}
```

### 执行操作

```ts
export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const orderService = req.scope.resolve("orderService")
  const { order_id } = req.body
  
  await orderService.cancel(order_id)
  
  res.json({ message: "Order cancelled" })
}
```

---

## PUT 请求

### 完全更新

```ts
export async function PUT(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const { id } = req.params
  const { name, price } = req.body
  
  const product = await productService.update(id, {
    title: name,
    variants: [{
      price: Number(price)
    }]
  })
  
  res.json({ product })
}
```

---

## PATCH 请求

### 部分更新

```ts
export async function PATCH(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const { id } = req.params
  const { price } = req.body
  
  const product = await productService.update(id, {
    variants: [{
      price: Number(price)
    }]
  })
  
  res.json({ product })
}
```

---

## DELETE 请求

### 删除资源

```ts
export async function DELETE(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const { id } = req.params
  
  await productService.delete(id)
  
  res.status(204).send()
}
```

---

## 路由路径模式

### 静态路径

```ts
// src/api/health/route.ts
// 路径: /api/health
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.json({ status: "ok" })
}
```

### 动态路径

```ts
// src/api/products/[id]/route.ts
// 路径: /api/products/:id
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { id } = req.params
  res.json({ productId: id })
}
```

### 嵌套路径

```ts
// src/api/orders/[id]/items/[itemId]/route.ts
// 路径: /api/orders/:id/items/:itemId
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { id, itemId } = req.params
  res.json({ orderId: id, itemId })
}
```

---

## 查询参数

### 基本查询参数

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { search, category, page, limit } = req.query
  
  res.json({
    search: String(search),
    category: String(category),
    page: Number(page),
    limit: Number(limit)
  })
}
```

### 数组查询参数

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { tags } = req.query
  
  const tagArray = Array.isArray(tags) 
    ? tags 
    : tags ? [tags] : []
  
  res.json({ tags: tagArray })
}
```

---

## 请求体结构

### JSON 请求体

```ts
export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { 
    name, 
    price, 
    description,
    category_id 
  } = req.body
  
  // 处理数据
}
```

### 表单数据

```ts
export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { file } = req.files
  
  // 处理文件上传
}
```

---

## 响应格式

### 成功响应

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.json({
    success: true,
    data: { /* ... */ },
    message: "Operation successful"
  })
}
```

### 分页响应

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.json({
    data: [],
    count: 100,
    limit: 10,
    offset: 0,
    total: 1000
  })
}
```

### 错误响应

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  try {
    // 业务逻辑
  } catch (error) {
    res.status(400).json({
      success: false,
      message: error.message,
      error: error.name
    })
  }
}
```

---

## 最佳实践

### RESTful 设计
- 使用适当的 HTTP 方法
- 使用清晰的路由命名
- 返回适当的状态码

### 错误处理
- 区分客户端和服务端错误
- 提供详细的错误消息
- 记录错误日志

### 性能
- 使用适当的缓存策略
- 实现分页
- 优化数据库查询

---

## 下一步

了解如何处理参数和验证请求数据。
