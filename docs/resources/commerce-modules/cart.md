# 购物车模块

在本节文档中，您将找到学习购物车模块以及如何在应用中使用它的资源。

Medusa 通过购物车模块提供开箱即用的购物车相关功能。购物车模块是一个独立的包，提供购物车领域的功能。

## 购物车功能

- **购物车管理**：创建、更新和删除购物车
- **商品管理**：添加、更新和删除购物车商品
- **优惠券应用**：应用促销优惠券到购物车
- **配送方式**：添加和管理配送方式
- **价格计算**：自动计算购物车总价、税额和折扣
- **购物车合并**：合并多个购物车

---

## 如何使用购物车模块

### 创建购物车

```ts
import { Modules } from "@medusajs/framework/utils"

const cartService = container.resolve(Modules.CART)

const cart = await cartService.createCart({
  region_id: "reg_123",
  items: [
    {
      variant_id: "var_123",
      quantity: 1,
    },
  ],
})
```

### 更新购物车

```ts
const updatedCart = await cartService.updateCart(cart.id, {
  items: [
    {
      variant_id: "var_123",
      quantity: 2,
    },
  ],
})
```

### 应用优惠券

```ts
const cartWithCoupon = await cartService.applyCoupon(cart.id, "SUMMER_SALE")
```

---

## 购物车状态

购物车可以处于以下状态：

| 状态 | 描述 |
|------|------|
| `active` | 活跃购物车，可以添加商品 |
| `completed` | 已完成的购物车，已转换为订单 |
| `deleted` | 已删除的购物车 |

---

## 购物车事件

购物车模块发出以下事件：

| 事件 | 描述 |
|------|------|
| `cart.created` | 购物车创建时 |
| `cart.updated` | 购物车更新时 |
| `cart.deleted` | 购物车删除时 |
| `cart.item_added` | 添加商品时 |
| `cart.item_removed` | 删除商品时 |

---

## 最佳实践

1. **使用工作流**：在工作流中使用购物车模块确保数据一致性
2. **监听事件**：使用订阅者监听购物车事件以执行自定义逻辑
3. **缓存购物车**：缓存购物车数据以提高性能
4. **验证数据**：在更新购物车前验证所有输入数据
