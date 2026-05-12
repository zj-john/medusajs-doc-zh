# UI Widgets

在本章中，您将学习如何创建和使用自定义 widgets 来扩展 Medusa 管理后台。

## 什么是 Widget

Widget 是可重用的 UI 组件，可以注入到管理后台的特定区域（zones）。它们允许您在现有页面上添加自定义功能。

## 创建 Widget

### 步骤 1：创建 Widget 文件

在 `src/admin/widgets` 目录中创建一个新的 widget 文件：

```tsx
// src/admin/widgets/brand-widget.tsx
import { defineWidgetConfig } from "@medusajs/admin-sdk"
import { Container, Heading } from "medusa-ui"

const BrandWidget = () => {
  const [brand, setBrand] = useState({
    name: "Acme"
  })

  return (
    <Container>
      <Heading level="h2">Brand</Heading>
      {brand && <span>Name: {brand.name}</span>}
    </Container>
  )
}

export const config = defineWidgetConfig({
  zone: "product.details.before",
})

export default BrandWidget
```

### 步骤 2：配置 Widget

`defineWidgetConfig` 接受以下配置选项：

| 选项 | 类型 | 描述 |
|------|------|------|
| `zone` | `string` | 要注入 widget 的区域 |
| `label` | `string` | 在 UI 中显示的标签 |
| `icon` | `ReactNode` | 导航中显示的图标 |

### 步骤 3：注册 Widget

Widget 会自动从 `src/admin/widgets` 目录加载，无需手动注册。

---

## Widget Zones

Medusa 管理后台提供了多个预定义的 zones，您可以将 widgets 注入其中：

### 产品相关 Zones
- `product.details.before`: 产品详情页面之前
- `product.details.after`: 产品详情页面之后
- `product.edit.before`: 产品编辑页面之前
- `product.edit.after`: 产品编辑页面之后

### 订单相关 Zones
- `order.details.before`: 订单详情页面之前
- `order.details.after`: 订单详情页面之后

### 客户相关 Zones
- `customer.details.before`: 客户详情页面之前
- `customer.details.after`: 客户详情页面之后

### 通用 Zones
- `sidebar`: 侧边栏
- `header`: 顶部导航栏

---

## 使用数据

Widgets 可以通过 API 客户端获取数据：

```tsx
import { useAdmin } from "@medusajs/admin-sdk"

const SalesWidget = () => {
  const { client } = useAdmin()
  const [sales, setSales] = useState([])

  useEffect(() => {
    const fetchSales = async () => {
      const { data } = await client.products.list()
      setSales(data)
    }
    fetchSales()
  }, [client])

  return (
    <div>
      <h3>Sales Overview</h3>
      <p>Total Products: {sales.length}</p>
    </div>
  )
}
```

---

## Widget 通信

Widgets 可以通过事件系统进行通信：

```tsx
import { useAdmin } from "@medusajs/admin-sdk"

const NotificationWidget = () => {
  const { emit, on } = useAdmin()

  useEffect(() => {
    const unsubscribe = on("order.created", (data) => {
      console.log("New order:", data)
    })
    return unsubscribe
  }, [on])

  const handleClick = () => {
    emit("custom.event", { message: "Hello" })
  }

  return <button onClick={handleClick}>Trigger Event</button>
}
```

---

## 最佳实践

### 性能
- 使用 `useMemo` 和 `useCallback` 优化性能
- 缓存 API 响应
- 避免不必要的重渲染

### 样式
- 使用 Medusa UI 组件库
- 遵循设计系统规范
- 保持响应式设计

### 测试
- 编写单元测试
- 测试不同屏幕尺寸
- 验证 accessibility

---

## 示例：创建销售统计 Widget

```tsx
import { defineWidgetConfig } from "@medusajs/admin-sdk"
import { Container, Card, Stat, Badge } from "medusa-ui"
import { useAdmin } from "@medusajs/admin-sdk"
import { useEffect, useState } from "react"

const SalesStatsWidget = () => {
  const { client } = useAdmin()
  const [stats, setStats] = useState({
    totalOrders: 0,
    totalRevenue: 0,
    averageOrderValue: 0
  })

  useEffect(() => {
    const fetchStats = async () => {
      try {
        const orders = await client.orders.list()
        const totalOrders = orders.data.length
        const totalRevenue = orders.data.reduce(
          (sum, order) => sum + (order.total || 0),
          0
        )
        const averageOrderValue = totalOrders > 0 
          ? (totalRevenue / totalOrders).toFixed(2) 
          : 0

        setStats({
          totalOrders,
          totalRevenue,
          averageOrderValue
        })
      } catch (error) {
        console.error("Failed to fetch stats:", error)
      }
    }

    fetchStats()
  }, [client])

  return (
    <Container>
      <Card>
        <Stat 
          label="Total Orders" 
          value={stats.totalOrders}
          trend={12}
          trendType="increase"
        />
        <Stat 
          label="Total Revenue" 
          value={`$${stats.totalRevenue}`}
          trend={8}
          trendType="increase"
        />
        <Stat 
          label="Average Order Value" 
          value={`$${stats.averageOrderValue}`}
          trend={5}
          trendType="increase"
        />
      </Card>
    </Container>
  )
}

export const config = defineWidgetConfig({
  zone: "sidebar",
  label: "Sales Stats"
})

export default SalesStatsWidget
```

---

## 下一步

了解如何创建自定义 UI routes 来添加完整的页面。
