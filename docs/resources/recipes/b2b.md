# B2B 电商解决方案

在本节文档中，您将找到构建 B2B 电商平台的完整指南。

## B2B 功能概述

B2B 电商需要以下核心功能：

- **客户组管理**：创建和管理企业客户组
- **分层定价**：为不同客户组设置不同价格
- **批量订单**：支持大规模订单
- **信用额度**：为企业客户提供信用支付
- **采购订单**：支持采购订单流程

---

## 客户组设置

### 创建 B2B 客户组

```ts
import { Modules } from "@medusajs/framework/utils"

const customerService = container.resolve(Modules.CUSTOMER)

const b2bGroup = await customerService.createCustomerGroups({
  name: "B2B Customers",
  description: "Enterprise customers",
})
```

### 添加客户到 B2B 组

```ts
await customerService.addCustomerToGroup(customerId, b2bGroup.id)
```

---

## 分层定价

### 创建 B2B 价格列表

```ts
const pricingService = container.resolve(Modules.PRICING)

const b2bPriceList = await pricingService.createPriceLists({
  title: "B2B Prices",
  description: "Special prices for B2B customers",
  type: "default",
  status: "active",
})
```

### 配置价格规则

```ts
await pricingService.createPriceRules({
  title: "B2B Discount",
  description: "10% discount for B2B customers",
  type: "percentage",
  value: 10,
  conditions: {
    customer_group_id: b2bGroup.id,
  },
})
```

---

## 批量订单

### 创建批量订单

```ts
const orderService = container.resolve(Modules.ORDER)

const bulkOrder = await orderService.createOrders({
  customer_id: customerId,
  items: [
    {
      variant_id: "var_123",
      quantity: 100,
    },
    {
      variant_id: "var_456",
      quantity: 50,
    },
  ],
})
```

### 设置最小订单量

```ts
const productService = container.resolve(Modules.PRODUCT)

await productService.update(variantId, {
  min_order_quantity: 10,
})
```

---

## 信用额度

### 设置信用额度

```ts
const customerService = container.resolve(Modules.CUSTOMER)

await customerService.updateCustomer(customerId, {
  credit_limit: 100000,
  credit_used: 0,
})
```

### 使用信用支付

```ts
const paymentService = container.resolve(Modules.PAYMENT)

await paymentService.createPaymentSession({
  cart_id: cartId,
  provider_id: "credit",
  data: {
    customer_id: customerId,
  },
})
```

---

## 采购订单

### 创建采购订单

```ts
const poService = container.resolve("purchaseOrderService")

const po = await poService.create({
  supplier_id: supplierId,
  items: [
    {
      product_id: productId,
      quantity: 100,
      unit_price: 1000,
    },
  ],
})
```

### 采购订单状态

| 状态 | 描述 |
|------|------|
| `pending` | 待审批 |
| `approved` | 已批准 |
| `ordered` | 已下单 |
| `received` | 已收货 |
| `cancelled` | 已取消 |

---

## 最佳实践

1. **客户细分**：根据企业规模和采购量细分客户
2. **定价策略**：提供有竞争力的 B2B 价格
3. **客户支持**：为 B2B 客户提供专门的客户支持
4. **报表分析**：提供详细的采购报表和分析
