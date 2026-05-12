# 创建自定义功能

在本章中，您将学习如何创建自定义功能来扩展 Medusa 应用。

## 创建自定义功能的步骤

### 步骤 1：规划功能

在开始开发之前，规划您的自定义功能：
- 功能需求
- 数据模型设计
- API 端点设计
- 管理后台集成

### 步骤 2：创建模块

```ts
// src/modules/custom-feature/index.ts
import { Module } from "@medusajs/framework"
import { CustomService } from "./service"

export const CUSTOM_FEATURE_MODULE = "custom-feature"

export default Module(CUSTOM_FEATURE_MODULE, {
  services: [
    {
      key: "customService",
      resolve: CustomService
    }
  ],
  migrations: [],
  routes: []
})
```

### 步骤 3：创建服务

```ts
// src/modules/custom-feature/service.ts
import { TransactionBaseService } from "@medusajs/framework"

export class CustomService extends TransactionBaseService {
  async create(data) {
    // 创建逻辑
  }

  async list(filters = {}, options = {}) {
    // 查询逻辑
  }

  async retrieve(id) {
    // 获取单个资源
  }

  async update(id, data) {
    // 更新逻辑
  }

  async delete(id) {
    // 删除逻辑
  }
}
```

---

## 示例：创建品牌管理功能

### 数据模型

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
}
```

### 服务实现

```ts
// src/modules/brand/service.ts
import { TransactionBaseService } from "@medusajs/framework"
import { BrandRepository } from "./repository"

export class BrandService extends TransactionBaseService {
  protected readonly brandRepository_: typeof BrandRepository

  constructor(container) {
    super(container)
    this.brandRepository_ = container.resolve("brandRepository")
  }

  async create(data: { name: string; description?: string; image?: string }) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    const brand = repo.create(data)
    return repo.save(brand)
  }

  async list(filters = {}, options = {}) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    return repo.find({ where: filters, ...options })
  }

  async retrieve(id: string) {
    const repo = this.activeManager_.withRepository(this.brandRepository_)
    const brand = await repo.findOne({ where: { id } })
    
    if (!brand) {
      throw new Error("Brand not found")
    }
    
    return brand
  }

  async update(id: string, data: Partial<{ name: string; description: string; image: string }>) {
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

### API 路由

```ts
// src/api/brands/route.ts
import { MedusaRequest, MedusaResponse } from "@medusajs/framework"

export async function GET(req: MedusaRequest, res: MedusaResponse) {
  const brandService = req.scope.resolve("brandService")
  const brands = await brandService.list()
  res.json({ brands })
}

export async function POST(req: MedusaRequest, res: MedusaResponse) {
  const brandService = req.scope.resolve("brandService")
  const brand = await brandService.create(req.body)
  res.status(201).json({ brand })
}
```

```ts
// src/api/brands/[id]/route.ts
import { MedusaRequest, MedusaResponse } from "@medusajs/framework"

export async function GET(req: MedusaRequest, res: MedusaResponse) {
  const brandService = req.scope.resolve("brandService")
  const brand = await brandService.retrieve(req.params.id)
  res.json({ brand })
}

export async function PUT(req: MedusaRequest, res: MedusaResponse) {
  const brandService = req.scope.resolve("brandService")
  const brand = await brandService.update(req.params.id, req.body)
  res.json({ brand })
}

export async function DELETE(req: MedusaRequest, res: MedusaResponse) {
  const brandService = req.scope.resolve("brandService")
  await brandService.delete(req.params.id)
  res.status(204).send()
}
```

### 管理后台集成

```tsx
// src/admin/ui-routes/brands.tsx
import { defineUiRouteConfig } from "@medusajs/admin-sdk"
import { Container, Heading, Table, Button } from "medusa-ui"
import { useState, useEffect } from "react"

const BrandsPage = () => {
  const { client } = useAdmin()
  const [brands, setBrands] = useState([])

  useEffect(() => {
    fetchBrands()
  }, [client])

  const fetchBrands = async () => {
    const { data } = await client.custom.brands.list()
    setBrands(data)
  }

  return (
    <Container>
      <Heading level="h1">Brand Management</Heading>
      <Button variant="primary">Create Brand</Button>
      <Table>
        <Table.Header>
          <Table.Row>
            <Table.HeaderCell>Name</Table.HeaderCell>
            <Table.HeaderCell>Description</Table.HeaderCell>
            <Table.HeaderCell>Actions</Table.HeaderCell>
          </Table.Row>
        </Table.Header>
        <Table.Body>
          {brands.map(brand => (
            <Table.Row key={brand.id}>
              <Table.Cell>{brand.name}</Table.Cell>
              <Table.Cell>{brand.description}</Table.Cell>
              <Table.Cell>
                <Button variant="outline">Edit</Button>
                <Button variant="danger">Delete</Button>
              </Table.Cell>
            </Table.Row>
          ))}
        </Table.Body>
      </Table>
    </Container>
  )
}

export const config = defineUiRouteConfig({
  route: "/brands",
  label: "Brands",
  icon: "Package",
})

export default BrandsPage
```

---

## 功能集成

### 与产品模块关联

```ts
// src/links/brand-product.ts
import { ModuleLink } from "@medusajs/framework"

export default ModuleLink({
  name: "brand-product",
  definition: {
    brand: {
      entity: "Brand",
      module: "brand",
      primary: true
    },
    product: {
      entity: "Product",
      module: "product"
    }
  },
  config: {
    relationship: "one-to-many"
  }
})
```

### 更新产品服务

```ts
// 在产品服务中添加品牌关联
async function getProductsByBrand(brandId: string) {
  const productService = container.resolve("productService")
  return productService.list({ brand_id: brandId })
}
```

---

## 最佳实践

### 代码组织
- 按功能模块组织代码
- 使用清晰的命名约定
- 保持代码模块化

### API 设计
- 遵循 RESTful 原则
- 使用适当的 HTTP 状态码
- 提供清晰的错误消息

### 测试
- 编写单元测试
- 进行集成测试
- 测试所有边界情况

---

## 下一步

了解如何调试和测试自定义功能。
