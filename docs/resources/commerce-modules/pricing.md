# 定价模块

在本节文档中，您将找到学习定价模块以及如何在应用中使用它的资源。

Medusa 通过定价模块提供开箱即用的定价相关功能。定价模块是一个独立的包，提供定价领域的功能。

## 定价功能

- **价格规则**：创建和管理价格规则
- **分层定价**：为不同数量设置不同价格
- **客户组定价**：为不同客户组设置不同价格
- **区域定价**：为不同区域设置不同价格
- **促销定价**：应用促销折扣
- **价格列表**：管理多个价格列表

---

## 价格规则

### 创建价格规则

```ts
import { Modules } from "@medusajs/framework/utils"

const pricingService = container.resolve(Modules.PRICING)

const priceRule = await pricingService.createPriceRules({
  title: "Wholesale Discount",
  description: "Discount for wholesale customers",
  type: "fixed",
  value: 1000,
  conditions: {
    quantity: {
      operator: ">=",
      value: 10,
    },
  },
})
```

### 应用价格规则

```ts
const adjustedPrice = await pricingService.applyPriceRules({
  variant_id: "var_123",
  quantity: 15,
  customer_group_id: "cg_123",
})
```

---

## 价格列表

### 创建价格列表

```ts
const priceList = await pricingService.createPriceLists({
  title: "VIP Prices",
  description: "Special prices for VIP customers",
  type: "sale",
  status: "active",
})
```

### 添加价格列表项

```ts
await pricingService.addPriceListItems(priceList.id, [
  {
    variant_id: "var_123",
    price: 2000,
  },
])
```

---

## 分层定价

### 创建分层价格

```ts
const tieredPrice = await pricingService.createTieredPrices({
  variant_id: "var_123",
  tiers: [
    {
      min_quantity: 1,
      max_quantity: 9,
      price: 3000,
    },
    {
      min_quantity: 10,
      max_quantity: 49,
      price: 2500,
    },
    {
      min_quantity: 50,
      price: 2000,
    },
  ],
})
```

---

## 定价优先级

价格按以下优先级应用：

1. **促销价格**：活动促销的价格
2. **价格列表**：特定价格列表的价格
3. **客户组价格**：特定客户组的价格
4. **区域价格**：特定区域的价格
5. **标准价格**：产品变体的默认价格

---

## 最佳实践

1. **使用价格列表**：为不同客户群体创建不同的价格列表
2. **分层定价**：鼓励批量购买
3. **促销活动**：定期创建促销活动
4. **监控价格变化**：使用事件监听价格变化
