# 调试与测试概述

在本章中，您将学习如何调试和测试 Medusa 应用。

## 调试与测试概述

调试和测试是开发过程中不可或缺的部分。Medusa 提供了多种工具和方法来帮助您调试代码和编写测试。

## 调试技巧

### 使用 console.log

```ts
export async function GET(req: MedusaRequest, res: MedusaResponse) {
  console.log("Request received:", req.query)
  
  const productService = req.scope.resolve("productService")
  const products = await productService.list()
  
  console.log("Products found:", products.length)
  
  res.json({ products })
}
```

### 使用 debugger 语句

```ts
export async function POST(req: MedusaRequest, res: MedusaResponse) {
  debugger // 在此处设置断点
  
  const { name, price } = req.body
  
  if (!name) {
    return res.status(400).json({ error: "Name is required" })
  }
  
  // 业务逻辑
}
```

### 使用 VS Code 调试配置

创建 `.vscode/launch.json`：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Medusa Dev",
      "program": "${workspaceFolder}/node_modules/@medusajs/framework/dist/cli/commands/dev.js",
      "cwd": "${workspaceFolder}",
      "args": ["--watch"],
      "skipFiles": ["<node_internals>/**"],
      "sourceMaps": true
    }
  ]
}
```

---

## 日志记录

### 使用内置日志

```ts
import { Logger } from "@medusajs/framework"

export class MyService extends TransactionBaseService {
  protected readonly logger_: Logger

  constructor(container) {
    super(container)
    this.logger_ = container.resolve("logger")
  }

  async doWork() {
    this.logger_.info("Starting work")
    
    try {
      // 业务逻辑
      this.logger_.debug("Work in progress")
      this.logger_.info("Work completed successfully")
    } catch (error) {
      this.logger_.error("Work failed", error)
      throw error
    }
  }
}
```

### 日志级别

| 级别 | 描述 | 用途 |
|------|------|------|
| `debug` | 调试信息 | 详细的开发信息 |
| `info` | 一般信息 | 正常运行信息 |
| `warn` | 警告信息 | 需要注意的情况 |
| `error` | 错误信息 | 错误和异常 |
| `fatal` | 致命错误 | 严重错误，应用可能崩溃 |

---

## 单元测试

### 测试设置

```ts
import { createContainer } from "@medusajs/framework"

describe("MyService", () => {
  let container
  let myService

  beforeAll(async () => {
    container = await createContainer()
    myService = container.resolve("myService")
  })

  afterAll(async () => {
    await container.dispose()
  })

  it("should do something", async () => {
    const result = await myService.doSomething()
    expect(result).toBeDefined()
  })
})
```

### 测试示例

```ts
import { ProductService } from "@medusajs/product"

describe("ProductService", () => {
  let container
  let productService: ProductService

  beforeAll(async () => {
    container = await createContainer()
    productService = container.resolve("productService")
  })

  afterAll(async () => {
    await container.dispose()
  })

  describe("create", () => {
    it("should create a product", async () => {
      const product = await productService.create({
        title: "Test Product",
        variants: [{ price: 10 }]
      })

      expect(product).toBeDefined()
      expect(product.id).toBeDefined()
      expect(product.title).toBe("Test Product")
    })
  })

  describe("retrieve", () => {
    it("should retrieve a product", async () => {
      const product = await productService.create({
        title: "Test Product",
        variants: [{ price: 10 }]
      })

      const retrieved = await productService.retrieve(product.id)

      expect(retrieved.id).toBe(product.id)
      expect(retrieved.title).toBe("Test Product")
    })

    it("should throw error if product not found", async () => {
      await expect(
        productService.retrieve("non-existent-id")
      ).rejects.toThrow()
    })
  })
})
```

---

## 集成测试

### API 测试

```ts
import supertest from "supertest"
import { createServer } from "@medusajs/framework"

describe("API Routes", () => {
  let server
  let request

  beforeAll(async () => {
    server = await createServer()
    request = supertest(server)
  })

  afterAll(async () => {
    await server.close()
  })

  describe("GET /api/products", () => {
    it("should return products", async () => {
      const response = await request.get("/api/products")
      
      expect(response.status).toBe(200)
      expect(Array.isArray(response.body.products)).toBe(true)
    })
  })

  describe("POST /api/products", () => {
    it("should create a product", async () => {
      const response = await request.post("/api/products").send({
        title: "Test Product",
        variants: [{ price: 10 }]
      })
      
      expect(response.status).toBe(201)
      expect(response.body.product).toBeDefined()
      expect(response.body.product.title).toBe("Test Product")
    })

    it("should return error if title is missing", async () => {
      const response = await request.post("/api/products").send({
        variants: [{ price: 10 }]
      })
      
      expect(response.status).toBe(400)
    })
  })
})
```

---

## E2E 测试

### 设置测试环境

```bash
# 安装测试依赖
npm install --save-dev @playwright/test
npx playwright install
```

### 编写 E2E 测试

```ts
import { test, expect } from "@playwright/test"

test("create product flow", async ({ page }) => {
  // 登录管理后台
  await page.goto("http://localhost:9000/app")
  await page.fill('input[name="email"]', "admin@example.com")
  await page.fill('input[name="password"]', "password")
  await page.click('button[type="submit"]')

  // 导航到产品页面
  await page.click('text="Products"')

  // 创建产品
  await page.click('text="Create Product"')
  await page.fill('input[name="title"]', "Test Product")
  await page.fill('input[name="price"]', "10")
  await page.click('text="Save"')

  // 验证产品创建
  await expect(page.locator('text="Test Product"')).toBeVisible()
})
```

---

## 测试最佳实践

### 测试组织
- 将测试文件放在 `tests` 目录中
- 按功能模块组织测试
- 使用描述性的测试名称

### 测试隔离
- 每个测试应该独立
- 使用 beforeEach/afterEach 清理状态
- 使用事务回滚数据库更改

### 测试覆盖
- 测试所有核心功能
- 测试边界情况
- 测试错误处理

---

## 调试最佳实践

### 日志记录
- 在关键路径添加日志
- 使用适当的日志级别
- 记录足够的上下文信息

### 断点调试
- 使用 debugger 语句
- 设置条件断点
- 检查调用栈和变量

### 错误追踪
- 使用错误监控工具
- 记录错误堆栈
- 复现和分析生产环境错误

---

## 下一步

了解如何部署和运行 Medusa 应用。
