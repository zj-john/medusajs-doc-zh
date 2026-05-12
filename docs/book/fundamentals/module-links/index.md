# 模块链接概述

在本章中，您将学习如何创建模块链接来建立不同模块之间的数据关联。

## 模块链接概述

模块链接允许您在不同模块的数据模型之间建立关联。这是 Medusa 模块化架构的核心特性之一。

## 创建模块链接

### 步骤 1：创建链接文件

在 `src/links` 目录中创建一个新的链接文件：

```ts
// src/links/brand-product-link.ts
import { ModuleLink } from "@medusajs/framework"

export default ModuleLink({
  name: "brand-product-link",
  definition: {
    brand: {
      entity: "Brand",
      module: "brand"
    },
    product: {
      entity: "Product",
      module: "product"
    }
  },
  config: {
    relationship: "one-to-many",
    cascade: true
  }
})
```

### 步骤 2：定义关系类型

| 关系类型 | 描述 |
|----------|------|
| `one-to-one` | 一对一关系 |
| `one-to-many` | 一对多关系 |
| `many-to-many` | 多对多关系 |

---

## 一对多关系

### 品牌到产品的关系

```ts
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
    relationship: "one-to-many",
    owner: "brand",
    inverseSide: "products",
    mappedBy: "brand"
  }
})
```

### 实体配置

```ts
// brand 模块实体
@Entity()
export class Brand {
  @PrimaryGeneratedColumn("uuid")
  id: string

  @Column()
  name: string

  @OneToMany(() => Product, product => product.brand)
  products: Product[]
}

// product 模块实体
@Entity()
export class Product {
  @PrimaryGeneratedColumn("uuid")
  id: string

  @Column()
  title: string

  @ManyToOne(() => Brand, brand => brand.products)
  @JoinColumn({ name: "brand_id" })
  brand: Brand
}
```

---

## 多对多关系

### 产品到类别关系

```ts
export default ModuleLink({
  name: "product-category",
  definition: {
    product: {
      entity: "Product",
      module: "product"
    },
    category: {
      entity: "Category",
      module: "category"
    }
  },
  config: {
    relationship: "many-to-many",
    joinTable: {
      name: "product_category",
      joinColumn: "product_id",
      inverseJoinColumn: "category_id"
    }
  }
})
```

### 实体配置

```ts
@Entity()
export class Product {
  @PrimaryGeneratedColumn("uuid")
  id: string

  @ManyToMany(() => Category)
  @JoinTable({
    name: "product_category",
    joinColumn: { name: "product_id" },
    inverseJoinColumn: { name: "category_id" }
  })
  categories: Category[]
}

@Entity()
export class Category {
  @PrimaryGeneratedColumn("uuid")
  id: string

  @ManyToMany(() => Product, product => product.categories)
  products: Product[]
}
```

---

## 一对一关系

### 用户到配置文件关系

```ts
export default ModuleLink({
  name: "user-profile",
  definition: {
    user: {
      entity: "User",
      module: "user",
      primary: true
    },
    profile: {
      entity: "Profile",
      module: "profile"
    }
  },
  config: {
    relationship: "one-to-one",
    owner: "user",
    inverseSide: "user"
  }
})
```

---

## 链接配置选项

### 级联操作

```ts
export default ModuleLink({
  name: "order-item",
  definition: {
    order: { entity: "Order", module: "order" },
    item: { entity: "OrderItem", module: "order" }
  },
  config: {
    relationship: "one-to-many",
    cascade: {
      insert: true,
      update: true,
      remove: true
    }
  }
})
```

### 延迟加载

```ts
export default ModuleLink({
  name: "product-variant",
  definition: {
    product: { entity: "Product", module: "product" },
    variant: { entity: "ProductVariant", module: "product" }
  },
  config: {
    relationship: "one-to-many",
    lazy: true
  }
})
```

---

## 使用链接

### 查询关联数据

```ts
const brandService = container.resolve("brandService")
const brand = await brandService.retrieve(brandId, {
  relations: ["products"]
})

console.log(brand.products) // 关联的产品列表
```

### 创建关联

```ts
const productService = container.resolve("productService")
const brandService = container.resolve("brandService")

const brand = await brandService.retrieve(brandId)
const product = await productService.create({
  title: "New Product",
  brand: brand
})
```

### 更新关联

```ts
const product = await productService.retrieve(productId)
const newBrand = await brandService.retrieve(newBrandId)

product.brand = newBrand
await productService.update(productId, { brand: newBrand })
```

---

## 链接生命周期

### 初始化链接

```ts
export default ModuleLink({
  name: "my-link",
  definition: { /* ... */ },
  config: { /* ... */ },
  async onInit() {
    console.log("Link initialized")
  }
})
```

### 销毁链接

```ts
export default ModuleLink({
  name: "my-link",
  definition: { /* ... */ },
  config: { /* ... */ },
  async onDestroy() {
    console.log("Link destroyed")
  }
})
```

---

## 示例：品牌-产品链接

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
    relationship: "one-to-many",
    owner: "brand",
    inverseSide: "products",
    mappedBy: "brand",
    cascade: {
      insert: true,
      update: true
    },
    lazy: false
  },
  async onInit() {
    console.log("Brand-product link initialized")
  }
})
```

```ts
// 使用链接
async function getBrandWithProducts(brandId: string) {
  const brandService = container.resolve("brandService")
  
  const brand = await brandService.retrieve(brandId, {
    relations: ["products"]
  })
  
  return {
    ...brand,
    productCount: brand.products.length
  }
}

async function createProductWithBrand(productData: { title: string; brandId: string }) {
  const productService = container.resolve("productService")
  const brandService = container.resolve("brandService")
  
  const brand = await brandService.retrieve(productData.brandId)
  
  return productService.create({
    title: productData.title,
    brand
  })
}
```

---

## 最佳实践

### 链接设计
- 使用描述性的链接名称
- 明确主从关系
- 合理配置级联操作

### 性能考虑
- 对大关系使用延迟加载
- 限制一次性加载的关联数量
- 使用查询优化

### 数据一致性
- 正确配置级联删除
- 处理软删除场景
- 验证关联完整性

---

## 下一步

了解如何创建自定义脚本和 CLI 命令来扩展 Medusa 的功能。
