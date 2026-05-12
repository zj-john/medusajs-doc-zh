# 路由配置

在本章中，您将学习如何配置和自定义 Medusa 管理后台的路由。

## 路由系统概述

Medusa 管理后台使用 React Router 进行路由管理。您可以创建自定义路由、修改现有路由或添加导航项。

## 默认路由

管理后台包含以下默认路由：

| 路由 | 描述 |
|------|------|
| `/app` | 首页仪表盘 |
| `/app/products` | 产品列表 |
| `/app/products/:id` | 产品详情 |
| `/app/orders` | 订单列表 |
| `/app/orders/:id` | 订单详情 |
| `/app/customers` | 客户列表 |
| `/app/customers/:id` | 客户详情 |
| `/app/settings` | 系统设置 |

---

## 创建自定义路由

### 步骤 1：创建路由组件

```tsx
// src/admin/ui-routes/reports.tsx
import { defineUiRouteConfig } from "@medusajs/admin-sdk"
import { Container, Heading } from "medusa-ui"

const ReportsPage = () => {
  return (
    <Container>
      <Heading level="h1">Reports</Heading>
      <p>Sales reports and analytics</p>
    </Container>
  )
}

export const config = defineUiRouteConfig({
  route: "/reports",
  label: "Reports",
  icon: "BarChart3",
})

export default ReportsPage
```

### 步骤 2：路由配置选项

| 选项 | 类型 | 描述 |
|------|------|------|
| `route` | `string` | 路由路径 |
| `label` | `string` | 导航标签 |
| `icon` | `string` | 图标名称 |
| `parent` | `string` | 父路由路径 |
| `permission` | `string` | 权限要求 |
| `order` | `number` | 导航顺序 |

---

## 嵌套导航

您可以创建嵌套的导航结构：

```tsx
// 父路由
export const config = defineUiRouteConfig({
  route: "/analytics",
  label: "Analytics",
  icon: "PieChart",
})

// 子路由 1
export const config = defineUiRouteConfig({
  route: "/analytics/sales",
  label: "Sales",
  parent: "/analytics",
})

// 子路由 2
export const config = defineUiRouteConfig({
  route: "/analytics/customers",
  label: "Customers",
  parent: "/analytics",
})
```

---

## 动态路由

您可以创建带有参数的动态路由：

```tsx
export const config = defineUiRouteConfig({
  route: "/products/:id/analytics",
  label: "Analytics",
})
```

在组件中获取参数：

```tsx
import { useParams } from "@medusajs/admin-sdk"

const ProductAnalytics = () => {
  const params = useParams<{ id: string }>()
  
  return <div>Product ID: {params.id}</div>
}
```

---

## 导航控制

### 程序化导航

```tsx
import { useNavigate } from "@medusajs/admin-sdk"

const MyComponent = () => {
  const navigate = useNavigate()

  const handleNavigate = () => {
    navigate("/products")
  }

  return <button onClick={handleNavigate}>Go to Products</button>
}
```

### 链接组件

```tsx
import { Link } from "@medusajs/admin-sdk"

const MyComponent = () => {
  return <Link to="/orders">View Orders</Link>
}
```

### 导航历史

```tsx
import { useNavigate } from "@medusajs/admin-sdk"

const MyComponent = () => {
  const navigate = useNavigate()

  const goBack = () => {
    navigate(-1)
  }

  return <button onClick={goBack}>Go Back</button>
}
```

---

## 权限控制

您可以为路由设置访问权限：

```tsx
export const config = defineUiRouteConfig({
  route: "/admin-settings",
  label: "Admin Settings",
  permission: "admin.settings.manage",
})
```

只有具有相应权限的用户才能访问该路由。

---

## 路由守卫

您可以创建路由守卫来控制访问：

```ts
import { createRouteGuard } from "@medusajs/admin-sdk"

const adminGuard = createRouteGuard((context) => {
  const { user } = context
  
  if (!user?.isAdmin) {
    return {
      redirectTo: "/login",
      message: "Only admins can access this page"
    }
  }
  
  return true
})

export const config = defineUiRouteConfig({
  route: "/admin-only",
  label: "Admin Only",
  guard: adminGuard,
})
```

---

## 布局定制

您可以为特定路由自定义布局：

```tsx
import { defineUiRouteConfig, Layout } from "@medusajs/admin-sdk"

const CustomLayout = ({ children }) => {
  return (
    <Layout sidebar={false}>
      {children}
    </Layout>
  )
}

export const config = defineUiRouteConfig({
  route: "/fullscreen",
  label: "Fullscreen",
  layout: CustomLayout,
})
```

---

## 最佳实践

### 路由命名
- 使用描述性的路由路径
- 保持路由结构一致
- 使用小写字母和连字符

### 导航结构
- 按功能组织导航
- 限制嵌套层级
- 使用适当的图标

### 性能优化
- 懒加载路由组件
- 代码分割
- 缓存页面数据

---

## 下一步

了解如何配置管理后台的环境变量和设置。
