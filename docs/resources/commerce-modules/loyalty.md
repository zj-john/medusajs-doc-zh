# 忠诚度模块

在本节文档中，您将找到学习忠诚度模块以及如何在应用中使用它的资源。

> **注意**：忠诚度模块是一个插件模块，需要额外安装。

Medusa 通过忠诚度模块提供忠诚度计划功能。这是一个可选的插件模块，可以为您的商店添加礼品卡和商店积分功能。

## 忠诚度功能

- **礼品卡管理**：创建和管理礼品卡产品和礼品卡
- **商店积分**：管理客户的商店积分余额
- **积分兑换**：允许客户使用积分支付订单
- **积分赚取**：设置赚取积分的规则
- **积分过期**：设置积分过期时间

---

## 礼品卡

### 创建礼品卡产品

```ts
import { Modules } from "@medusajs/framework/utils"

const loyaltyService = container.resolve(Modules.LOYALTY)

const giftCardProduct = await loyaltyService.createGiftCardProducts({
  title: "Gift Card",
  description: "A beautiful gift card",
  prices: [
    {
      amount: 5000,
      currency_code: "usd",
    },
  ],
})
```

### 创建礼品卡

```ts
const giftCard = await loyaltyService.createGiftCards({
  gift_card_product_id: giftCardProduct.id,
  balance: 5000,
  code: "GIFT-123",
})
```

### 兑换礼品卡

```ts
const result = await loyaltyService.redeemGiftCard({
  code: "GIFT-123",
  amount: 2500,
  order_id: "order_123",
})
```

---

## 商店积分

### 创建商店积分

```ts
const storeCredit = await loyaltyService.createStoreCredits({
  customer_id: "cust_123",
  amount: 10000,
  description: "Sign-up bonus",
})
```

### 使用商店积分

```ts
const result = await loyaltyService.useStoreCredit({
  customer_id: "cust_123",
  amount: 5000,
  order_id: "order_123",
})
```

### 赚取积分

```ts
await loyaltyService.addStoreCredit({
  customer_id: "cust_123",
  amount: 1000,
  description: "Purchase reward",
})
```

---

## 积分规则

### 设置赚取规则

```ts
const rule = await loyaltyService.createEarningRules({
  name: "Purchase Reward",
  description: "Earn 1 point per $1 spent",
  type: "purchase",
  value: 1,
  trigger: {
    event: "order.placed",
    condition: {
      total: {
        operator: ">",
        value: 0,
      },
    },
  },
})
```

### 设置过期规则

```ts
const expirationRule = await loyaltyService.createExpirationRules({
  name: "1 Year Expiry",
  description: "Points expire after 1 year",
  duration: 365,
  duration_unit: "day",
})
```

---

## 最佳实践

1. **促销活动**：使用礼品卡作为促销工具
2. **客户奖励**：为忠实客户提供积分奖励
3. **积分过期**：设置合理的积分过期时间
4. **积分兑换**：提供多种积分兑换选项
