# 模块依赖

在本章中，您将学习如何管理模块之间的依赖关系。

## 依赖管理概述

Medusa 模块系统支持声明和管理模块之间的依赖关系。这允许您创建模块化、可组合的应用架构。

## 声明依赖

### 基本依赖声明

```ts
import { Module } from "@medusajs/framework"
import { ProductModule } from "@medusajs/product"

export default Module("my-module", {
  imports: [ProductModule],
  services: [MyService]
})
```

### 多个依赖

```ts
import { Module } from "@medusajs/framework"
import { ProductModule } from "@medusajs/product"
import { InventoryModule } from "@medusajs/inventory"
import { PricingModule } from "@medusajs/pricing"

export default Module("my-module", {
  imports: [ProductModule, InventoryModule, PricingModule],
  services: [MyService]
})
```

---

## 使用依赖服务

### 在服务中使用依赖

```ts
import { TransactionBaseService } from "@medusajs/framework"

export class MyService extends TransactionBaseService {
  async doSomething() {
    const productService = this.container.resolve("productService")
    const inventoryService = this.container.resolve("inventoryService")
    
    const products = await productService.list()
    const inventory = await inventoryService.list()
    
    return { products, inventory }
  }
}
```

### 在工作流中使用依赖

```ts
import { createWorkflow, Step } from "@medusajs/framework/workflows"

const myStep = Step(
  "my-step",
  async (input, { container }) => {
    const productService = container.resolve("productService")
    return productService.list()
  }
)

export const myWorkflow = createWorkflow(
  "my-workflow",
  (input) => myStep(input)
)
```

---

## 依赖注入

### 构造函数注入

```ts
import { TransactionBaseService } from "@medusajs/framework"

export class OrderService extends TransactionBaseService {
  protected readonly productService_: ProductService
  protected readonly inventoryService_: InventoryService

  constructor(container) {
    super(container)
    this.productService_ = container.resolve("productService")
    this.inventoryService_ = container.resolve("inventoryService")
  }

  async createOrder(items) {
    // 使用 productService_ 和 inventoryService_
  }
}
```

### 属性注入

```ts
import { Inject } from "@medusajs/framework"

export class OrderService extends TransactionBaseService {
  @Inject("productService")
  protected readonly productService_: ProductService

  @Inject("inventoryService")
  protected readonly inventoryService_: InventoryService

  async createOrder(items) {
    // 使用注入的服务
  }
}
```

---

## 可选依赖

### 声明可选依赖

```ts
import { Module } from "@medusajs/framework"

export default Module("my-module", {
  imports: [
    { module: "optional-module", optional: true }
  ],
  services: [MyService]
})
```

### 检查可选依赖

```ts
export class MyService extends TransactionBaseService {
  async doSomething() {
    const optionalService = this.container.resolve("optionalService", { strict: false })
    
    if (optionalService) {
      return optionalService.doWork()
    }
    
    return null
  }
}
```

---

## 依赖顺序

### 控制初始化顺序

```ts
import { Module } from "@medusajs/framework"

export default Module("my-module", {
  imports: [ProductModule],
  services: [MyService],
  priority: 10  // 数字越小越先初始化
})
```

### 循环依赖处理

Medusa 自动处理循环依赖，但建议避免：

```ts
// Module A
export default Module("module-a", {
  imports: ["module-b"],
  services: [AService]
})

// Module B  
export default Module("module-b", {
  imports: ["module-a"],  // 循环依赖
  services: [BService]
})
```

---

## 依赖版本控制

### 指定版本范围

```ts
import { Module } from "@medusajs/framework"

export default Module("my-module", {
  imports: [
    { 
      module: "product-module", 
      version: "^1.0.0" 
    }
  ]
})
```

### 版本约束

| 约束 | 描述 |
|------|------|
| `^1.0.0` | 兼容 1.x.x |
| `~1.0.0` | 兼容 1.0.x |
| `>=1.0.0` | 大于等于 1.0.0 |
| `1.x` | 任意 1.x 版本 |

---

## 动态依赖

### 条件依赖

```ts
import { Module } from "@medusajs/framework"

const modules = []

if (process.env.USE_FEATURE_X) {
  modules.push(FeatureXModule)
}

export default Module("my-module", {
  imports: modules,
  services: [MyService]
})
```

### 运行时依赖

```ts
export class MyService extends TransactionBaseService {
  async useFeature(featureName: string) {
    try {
      const featureService = this.container.resolve(`${featureName}Service`)
      return featureService.run()
    } catch {
      throw new Error(`Feature ${featureName} not available`)
    }
  }
}
```

---

## 依赖解析策略

### 按名称解析

```ts
const service = container.resolve("productService")
```

### 按类型解析

```ts
import { ProductService } from "@medusajs/product"

const service = container.resolve(ProductService)
```

### 解析所有匹配服务

```ts
const services = container.resolveAll("paymentProvider")
```

---

## 示例：订单模块依赖

```ts
// src/modules/order/index.ts
import { Module } from "@medusajs/framework"
import { ProductModule } from "@medusajs/product"
import { InventoryModule } from "@medusajs/inventory"
import { PricingModule } from "@medusajs/pricing"
import { PaymentModule } from "@medusajs/payment"
import { OrderService } from "./service"

export const ORDER_MODULE = "order"

export default Module(ORDER_MODULE, {
  imports: [
    ProductModule,
    InventoryModule,
    PricingModule,
    { module: PaymentModule, optional: true }
  ],
  services: [
    {
      key: "orderService",
      resolve: OrderService
    }
  ],
  migrations: [],
  routes: []
})
```

```ts
// src/modules/order/service.ts
import { TransactionBaseService } from "@medusajs/framework"
import type { ProductService } from "@medusajs/product"
import type { InventoryService } from "@medusajs/inventory"
import type { PricingService } from "@medusajs/pricing"
import type { PaymentService } from "@medusajs/payment"

export class OrderService extends TransactionBaseService {
  protected readonly productService_: ProductService
  protected readonly inventoryService_: InventoryService
  protected readonly pricingService_: PricingService
  protected readonly paymentService_?: PaymentService

  constructor(container) {
    super(container)
    this.productService_ = container.resolve("productService")
    this.inventoryService_ = container.resolve("inventoryService")
    this.pricingService_ = container.resolve("pricingService")
    
    try {
      this.paymentService_ = container.resolve("paymentService")
    } catch {
      // 可选依赖，可能不存在
    }
  }

  async createOrder(items: Array<{ productId: string; quantity: number }>) {
    const products = await this.productService_.list({
      id: items.map(i => i.productId)
    })

    const inventory = await this.inventoryService_.list({
      product_id: items.map(i => i.productId)
    })

    const prices = await this.pricingService_.getPrices({
      product_ids: items.map(i => i.productId)
    })

    // 创建订单逻辑
    const order = {
      items,
      products,
      inventory,
      prices
    }

    if (this.paymentService_) {
      await this.paymentService_.create(order)
    }

    return order
  }
}
```

---

## 最佳实践

### 依赖设计
- 最小化依赖数量
- 使用可选依赖处理可选功能
- 避免循环依赖

### 服务解析
- 在构造函数中解析依赖
- 使用类型安全的依赖注入
- 处理可选依赖的缺失

### 模块化原则
- 遵循单一职责原则
- 保持模块独立
- 使用接口定义依赖契约

---

## 下一步

了解如何创建模块链接来建立不同模块之间的数据关联。
