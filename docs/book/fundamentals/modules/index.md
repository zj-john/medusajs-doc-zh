# 模块系统概述

在本章中，您将学习如何创建和使用自定义模块来扩展 Medusa 的功能。

## 模块系统概述

Medusa 的模块系统允许您创建可重用的功能模块。模块可以包含业务逻辑、数据模型和 API 路由。

## 创建模块

### 步骤 1：创建模块目录

在 `src/modules` 目录中创建一个新的模块目录：

```
src/modules/
└── brand/
    ├── index.ts
    ├── service.ts
    ├── migrations/
    └── api/
```

### 步骤 2：定义模块配置

```ts
// src/modules/brand/index.ts
import { Module } from "@medusajs/framework"
import { BrandService } from "./service"

export const BRAND_MODULE = "brand"

export default Module(BRAND_MODULE, {
  services: [BrandService],
  migrations: [],
  routes: []
})
```

### 步骤 3：创建服务

```ts
// src/modules/brand/service.ts
import { TransactionBaseService } from "@medusajs/framework"
import { BrandRepository } from "./repository"
import { Brand } from "./models"

export class BrandService extends TransactionBaseService {
  protected readonly brandRepository_: typeof BrandRepository

  constructor(container) {
    super(container)
    this.brandRepository_ = container.resolve("brandRepository")
  }

  async create(data: { name: string }) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    const brand = await repo.create(data)
    return repo.save(brand)
  }

  async list(filters = {}, options = {}) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    return repo.find(filters, options)
  }

  async retrieve(id: string) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    const brand = await repo.findOne({ where: { id } })
    
    if (!brand) {
      throw new Error("Brand not found")
    }
    
    return brand
  }

  async update(id: string, data: Partial<{ name: string }>) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    await repo.update(id, data)
    return this.retrieve(id)
  }

  async delete(id: string) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    await repo.delete(id)
  }
}
```

---

## 模块配置

### 服务注册

```ts
export default Module(BRAND_MODULE, {
  services: [
    {
      key: "brandService",
      resolve: BrandService
    }
  ]
})
```

### 数据库迁移

```ts
export default Module(BRAND_MODULE, {
  migrations: [
    require("./migrations/1690000000000-create-brand-table")
  ]
})
```

### API 路由

```ts
export default Module(BRAND_MODULE, {
  routes: [
    {
      path: "/brands",
      method: "get",
      handler: "brandService.list"
    }
  ]
})
```

---

## 模块依赖

### 声明依赖

```ts
import { Module } from "@medusajs/framework"

export default Module(BRAND_MODULE, {
  imports: [ProductModule],
  services: [BrandService]
})
```

### 使用其他模块的服务

```ts
export class BrandService extends TransactionBaseService {
  async create(data) {
    const productService = this.container.resolve("productService")
    // 使用 productService
  }
}
```

---

## 模块生命周期

### 初始化钩子

```ts
export default Module(BRAND_MODULE, {
  services: [BrandService],
  async onModuleInit() {
    console.log("Brand module initialized")
  }
})
```

### 销毁钩子

```ts
export default Module(BRAND_MODULE, {
  services: [BrandService],
  async onModuleDestroy() {
    console.log("Brand module destroyed")
  }
})
```

---

## 数据模型

### 创建实体

```ts
// src/modules/brand/models/brand.ts
import { Column, Entity, PrimaryGeneratedColumn } from "typeorm"

@Entity()
export class Brand {
  @PrimaryGeneratedColumn("uuid")
  id: string

  @Column()
  name: string

  @Column({ nullable: true })
  description: string

  @Column({ nullable: true })
  image: string

  @Column({ type: "timestamptz", default: () => "CURRENT_TIMESTAMP" })
  created_at: Date

  @Column({ type: "timestamptz", default: () => "CURRENT_TIMESTAMP" })
  updated_at: Date
}
```

### 创建仓库

```ts
// src/modules/brand/repository.ts
import { Repository } from "typeorm"
import { Brand } from "./models/brand"

export const BrandRepository = Repository.extend({
  async findByName(name: string) {
    return this.findOne({ where: { name } })
  }
})
```

---

## 示例：完整的品牌模块

```ts
// src/modules/brand/index.ts
import { Module } from "@medusajs/framework"
import { BrandService } from "./service"
import { BrandRepository } from "./repository"
import { Brand } from "./models/brand"

export const BRAND_MODULE = "brand"

export default Module(BRAND_MODULE, {
  imports: [],
  entities: [Brand],
  repositories: [BrandRepository],
  services: [
    {
      key: "brandService",
      resolve: BrandService
    }
  ],
  migrations: [
    require("./migrations/1690000000000-create-brand-table")
  ],
  routes: [
    {
      path: "/brands",
      method: "get",
      handler: "brandService.list"
    },
    {
      path: "/brands",
      method: "post",
      handler: "brandService.create"
    },
    {
      path: "/brands/:id",
      method: "get",
      handler: "brandService.retrieve"
    },
    {
      path: "/brands/:id",
      method: "put",
      handler: "brandService.update"
    },
    {
      path: "/brands/:id",
      method: "delete",
      handler: "brandService.delete"
    }
  ],
  async onModuleInit() {
    console.log("Brand module initialized")
  }
})
```

---

## 模块配置选项

| 选项 | 类型 | 描述 |
|------|------|------|
| `imports` | `Module[]` | 依赖的模块列表 |
| `entities` | `Function[]` | 数据库实体 |
| `repositories` | `Function[]` | 数据仓库 |
| `services` | `ServiceConfig[]` | 服务配置 |
| `migrations` | `Function[]` | 数据库迁移 |
| `routes` | `RouteConfig[]` | API 路由 |
| `onModuleInit` | `Function` | 初始化钩子 |
| `onModuleDestroy` | `Function` | 销毁钩子 |

---

## 最佳实践

### 模块设计
- 每个模块专注于一个功能领域
- 保持模块独立和可重用
- 使用清晰的命名约定

### 服务设计
- 继承 `TransactionBaseService`
- 使用依赖注入
- 实现标准的 CRUD 操作

### 数据模型
- 使用 TypeORM 实体
- 定义适当的索引
- 考虑数据关系

---

## 下一步

了解如何创建模块链接来建立不同模块之间的数据关联。
