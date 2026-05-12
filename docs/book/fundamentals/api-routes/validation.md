# 请求验证

在本章中，您将学习如何验证 API 请求数据。

## 验证概述

Medusa 提供了强大的验证系统，使用 Zod 来验证请求数据。您可以验证查询参数、路径参数和请求体。

## 基本验证

### 验证请求体

```ts
import { z } from "zod"
import { validate, MedusaRequest, MedusaResponse } from "@medusajs/framework"

const schema = z.object({
  name: z.string().min(1, "Name is required"),
  price: z.number().positive("Price must be positive"),
  description: z.string().optional()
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
  // req.body 已通过验证
  res.json({ data: req.body })
}
```

### 验证查询参数

```ts
const querySchema = z.object({
  limit: z.coerce.number().min(1).max(100).default(10),
  offset: z.coerce.number().min(0).default(0)
})

export const config = {
  validate: {
    query: validate(querySchema)
  }
}
```

### 验证路径参数

```ts
const paramsSchema = z.object({
  id: z.string().uuid("Invalid UUID")
})

export const config = {
  validate: {
    params: validate(paramsSchema)
  }
}
```

---

## Zod 模式参考

### 基本类型

```ts
z.string()        // 字符串
z.number()        // 数字
z.boolean()       // 布尔值
z.date()          // 日期
z.null()          // null
z.undefined()     // undefined
z.any()           // 任意类型
```

### 字符串验证

```ts
z.string()
  .min(1)           // 最小长度
  .max(100)         // 最大长度
  .email()          // 邮箱格式
  .url()            // URL 格式
  .regex(/pattern/) // 正则表达式
```

### 数字验证

```ts
z.number()
  .min(0)           // 最小值
  .max(100)         // 最大值
  .positive()       // 正数
  .negative()       // 负数
  .int()            // 整数
```

### 对象验证

```ts
z.object({
  name: z.string(),
  price: z.number(),
  tags: z.array(z.string()).optional()
})
```

### 数组验证

```ts
z.array(z.string())        // 字符串数组
z.array(z.number())        // 数字数组
z.array(z.object({}))      // 对象数组
```

---

## 自定义验证

### 自定义错误消息

```ts
const schema = z.object({
  email: z.string().email("Invalid email format"),
  age: z.number().min(18, "Must be at least 18")
})
```

### 自定义验证函数

```ts
const passwordSchema = z.string().refine(
  (value) => value.length >= 8,
  {
    message: "Password must be at least 8 characters",
    path: ["password"]
  }
)
```

### 异步验证

```ts
const emailSchema = z.string().email().refine(
  async (email) => {
    const exists = await checkEmailExists(email)
    return !exists
  },
  {
    message: "Email already exists"
  }
)
```

---

## 验证配置

### 完整配置示例

```ts
import { z } from "zod"
import { validate } from "@medusajs/framework"

const paramsSchema = z.object({
  id: z.string().uuid()
})

const querySchema = z.object({
  fields: z.string().optional()
})

const bodySchema = z.object({
  title: z.string().min(1),
  price: z.coerce.number().positive()
})

export const config = {
  validate: {
    params: validate(paramsSchema),
    query: validate(querySchema),
    body: validate(bodySchema)
  }
}
```

### 自定义验证器

```ts
import { MedusaRequest, MedusaResponse, NextFunction } from "@medusajs/framework"

export async function customValidator(
  req: MedusaRequest,
  res: MedusaResponse,
  next: NextFunction
) {
  const { name } = req.body
  
  if (!name || name.length < 3) {
    return res.status(400).json({
      error: "Name must be at least 3 characters"
    })
  }
  
  next()
}

export const config = {
  middleware: [customValidator]
}
```

---

## 错误处理

### 验证错误响应

当验证失败时，Medusa 会自动返回以下格式的错误：

```json
{
  "message": "Validation failed",
  "details": [
    {
      "path": ["name"],
      "message": "Name is required"
    }
  ]
}
```

### 自定义错误处理

```ts
import { MedusaError } from "@medusajs/framework"

export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  try {
    // 业务逻辑
  } catch (error) {
    if (error instanceof MedusaError) {
      res.status(error.statusCode).json({
        message: error.message,
        code: error.code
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

## 示例：完整的产品创建 API

```ts
import { z } from "zod"
import { validate, MedusaRequest, MedusaResponse } from "@medusajs/framework"

const schema = z.object({
  title: z.string().min(1, "Title is required"),
  description: z.string().optional(),
  variants: z.array(
    z.object({
      sku: z.string().min(1),
      price: z.coerce.number().positive("Price must be positive"),
      inventory_quantity: z.coerce.number().min(0).optional()
    })
  ).min(1, "At least one variant is required"),
  category_id: z.string().uuid().optional()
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
  const productService = req.scope.resolve("productService")
  
  const product = await productService.create(req.body)
  
  res.status(201).json({ product })
}
```

---

## 最佳实践

### 验证位置
- 始终验证所有输入
- 在路由层进行验证
- 使用 Zod 进行类型安全验证

### 错误消息
- 提供清晰的错误消息
- 包含字段路径
- 使用用户友好的语言

### 性能优化
- 避免复杂的验证逻辑
- 缓存验证结果
- 使用异步验证 sparingly

---

## 下一步

了解如何处理 API 响应和错误。
