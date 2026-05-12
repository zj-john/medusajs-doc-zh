# API 路由概述

在本章中，您将学习如何创建和使用自定义 API 路由来扩展 Medusa 应用。

## API 路由系统概述

Medusa 使用 Express.js 作为其 HTTP 框架。您可以创建自定义 API 路由来添加新的端点或覆盖现有端点。

## 创建 API 路由

### 步骤 1：创建路由文件

在 `src/api` 目录中创建一个新的路由文件：

```ts
// src/api/hello/route.ts
import { MedusaRequest, MedusaResponse } from "@medusajs/framework"

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.json({
    message: "Hello from Medusa!"
  })
}
```

### 步骤 2：支持的 HTTP 方法

您可以导出以下 HTTP 方法：

| 方法 | 描述 |
|------|------|
| `GET` | 获取资源 |
| `POST` | 创建资源 |
| `PUT` | 更新资源 |
| `PATCH` | 部分更新资源 |
| `DELETE` | 删除资源 |

### 步骤 3：路由路径

路由路径由文件位置决定：

- `src/api/hello/route.ts` → `/api/hello`
- `src/api/products/[id]/route.ts` → `/api/products/:id`

---

## 请求处理

### 获取查询参数

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { limit, offset } = req.query
  
  res.json({
    limit: Number(limit),
    offset: Number(offset)
  })
}
```

### 获取路径参数

```ts
// src/api/products/[id]/route.ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { id } = req.params
  
  res.json({ productId: id })
}
```

### 获取请求体

```ts
export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { name, price } = req.body
  
  res.json({
    message: `Created product: ${name}`,
    price
  })
}
```

---

## 使用容器

您可以从容器中解析服务：

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const productService = req.scope.resolve("productService")
  const products = await productService.list()
  
  res.json({ products })
}
```

---

## 响应处理

### 成功响应

```ts
export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.json({ data: "success" })
}
```

### 设置状态码

```ts
export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.status(201).json({ message: "Created" })
}
```

### 错误响应

```ts
import { MedusaError } from "@medusajs/framework"

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  try {
    // 业务逻辑
  } catch (error) {
    if (error instanceof MedusaError) {
      res.status(error.statusCode).json({
        message: error.message
      })
    } else {
      res.status(500).json({
        message: "Internal Server Error"
      })
    }
  }
}
```

---

## 中间件

### 使用内置中间件

```ts
import { authenticate, requireAdmin } from "@medusajs/framework"

export const config = {
  middleware: [authenticate(), requireAdmin()]
}

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  res.json({ message: "Admin only" })
}
```

### 创建自定义中间件

```ts
import { MedusaRequest, MedusaResponse, NextFunction } from "@medusajs/framework"

export async function myMiddleware(
  req: MedusaRequest,
  res: MedusaResponse,
  next: NextFunction
) {
  // 自定义逻辑
  console.log("Request received")
  next()
}

export const config = {
  middleware: [myMiddleware]
}
```

---

## 验证

### 使用 Zod 验证

```ts
import { z } from "zod"
import { validate } from "@medusajs/framework"

const schema = z.object({
  name: z.string().min(1),
  price: z.number().positive()
})

export const config = {
  validate: {
    body: validate(schema)
  }
}

export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  // req.body 已经通过验证
  res.json({ message: "Validated" })
}
```

---

## 示例：创建品牌 API

```ts
// src/api/brands/route.ts
import { MedusaRequest, MedusaResponse } from "@medusajs/framework"

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const brandService = req.scope.resolve("brandService")
  const brands = await brandService.list()
  
  res.json({ brands })
}

export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const brandService = req.scope.resolve("brandService")
  const { name } = req.body
  
  const brand = await brandService.create({ name })
  
  res.status(201).json({ brand })
}
```

```ts
// src/api/brands/[id]/route.ts
import { MedusaRequest, MedusaResponse } from "@medusajs/framework"

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const brandService = req.scope.resolve("brandService")
  const { id } = req.params
  
  const brand = await brandService.retrieve(id)
  
  res.json({ brand })
}

export async function PUT(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const brandService = req.scope.resolve("brandService")
  const { id } = req.params
  const { name } = req.body
  
  const brand = await brandService.update(id, { name })
  
  res.json({ brand })
}

export async function DELETE(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const brandService = req.scope.resolve("brandService")
  const { id } = req.params
  
  await brandService.delete(id)
  
  res.status(204).send()
}
```

---

## 最佳实践

### 错误处理
- 使用 try-catch 包裹业务逻辑
- 返回适当的 HTTP 状态码
- 提供清晰的错误消息

### 性能优化
- 使用缓存
- 分页返回数据
- 避免 N+1 查询

### 安全性
- 验证所有输入
- 使用适当的认证
- 限制请求频率

---

## 下一步

了解如何创建工作流来实现业务逻辑。
