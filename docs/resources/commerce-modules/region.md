# 区域模块

在本节文档中，您将找到学习区域模块以及如何在应用中使用它的资源。

Medusa 通过区域模块提供开箱即用的区域相关功能。区域模块是一个独立的包，提供区域领域的功能。

## 区域功能

- **区域管理**：创建和管理销售区域
- **货币管理**：为区域设置货币
- **税务管理**：为区域配置税务
- **配送管理**：为区域设置配送选项
- **价格管理**：为区域设置价格

---

## 区域管理

### 创建区域

```ts
import { Modules } from "@medusajs/framework/utils"

const regionService = container.resolve(Modules.REGION)

const region = await regionService.createRegions({
  name: "North America",
  currency_code: "usd",
  tax_code: "US",
  countries: ["US", "CA"],
})
```

### 更新区域

```ts
const updatedRegion = await regionService.updateRegion(region.id, {
  name: "North America Region",
  include_taxes: true,
})
```

### 获取区域

```ts
const regions = await regionService.list({
  currency_code: "usd",
})
```

---

## 货币管理

### 设置货币

```ts
await regionService.updateRegion(region.id, {
  currency_code: "cad",
})
```

### 添加多种货币

```ts
await regionService.addCurrency(region.id, "eur")
```

### 移除货币

```ts
await regionService.removeCurrency(region.id, "eur")
```

---

## 税务配置

### 设置默认税率

```ts
await regionService.setDefaultTaxRate(region.id, 0.08)
```

### 设置税务规则

```ts
await regionService.createTaxRule({
  region_id: region.id,
  rate: 0.08,
  name: "Sales Tax",
  code: "SALES",
})
```

---

## 区域事件

| 事件 | 描述 |
|------|------|
| `region.created` | 区域创建时 |
| `region.updated` | 区域更新时 |
| `region.deleted` | 区域删除时 |

---

## 最佳实践

1. **合理划分区域**：根据业务需求划分销售区域
2. **多货币支持**：为国际化商店支持多种货币
3. **税务合规**：确保税务配置符合当地法规
4. **配送区域**：为不同区域设置不同的配送选项
