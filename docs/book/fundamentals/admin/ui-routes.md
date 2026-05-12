# UI Routes

在本章中，您将学习如何创建自定义 UI routes 来扩展 Medusa 管理后台。

## 什么是 UI Route

UI Route 是管理后台中的一个完整页面。您可以创建自定义页面来添加新功能或替换现有页面。

## 创建 UI Route

### 步骤 1：创建 Route 文件

在 `src/admin/ui-routes` 目录中创建一个新的 route 文件：

```tsx
// src/admin/ui-routes/custom-page.tsx
import { defineUiRouteConfig } from "@medusajs/admin-sdk"
import { Container, Heading, Button } from "medusa-ui"

const CustomPage = () => {
  return (
    <Container>
      <Heading level="h1">Custom Page</Heading>
      <p>This is a custom page in the Medusa Admin.</p>
      <Button variant="primary">Click Me</Button>
    </Container>
  )
}

export const config = defineUiRouteConfig({
  route: "/custom",
  label: "Custom",
  icon: "Package",
})

export default CustomPage
```

### 步骤 2：配置 Route

`defineUiRouteConfig` 接受以下配置选项：

| 选项 | 类型 | 描述 |
|------|------|------|
| `route` | `string` | 页面路径 |
| `label` | `string` | 导航中显示的标签 |
| `icon` | `string` | 导航图标名称 |
| `parent` | `string` | 父导航项 |
| `permission` | `string` | 访问权限 |

### 步骤 3：注册 Route

UI Route 会自动从 `src/admin/ui-routes` 目录加载。

---

## Route 配置详解

### Route 路径

路径可以包含参数：

```tsx
export const config = defineUiRouteConfig({
  route: "/products/:id/custom",
  label: "Custom Tab",
})
```

### 嵌套路由

您可以创建嵌套路由：

```tsx
// 父路由
export const config = defineUiRouteConfig({
  route: "/my-section",
  label: "My Section",
})

// 子路由
export const config = defineUiRouteConfig({
  route: "/my-section/sub-page",
  label: "Sub Page",
  parent: "/my-section",
})
```

### 权限控制

您可以限制对 route 的访问：

```tsx
export const config = defineUiRouteConfig({
  route: "/admin-only",
  label: "Admin Only",
  permission: "admin.access",
})
```

---

## 使用导航

您可以使用 `useNavigate` hook 进行导航：

```tsx
import { useNavigate } from "@medusajs/admin-sdk"

const MyComponent = () => {
  const navigate = useNavigate()

  const handleClick = () => {
    navigate("/products")
  }

  return <button onClick={handleClick}>Go to Products</button>
}
```

---

## 使用 URL 参数

您可以使用 `useParams` hook 获取 URL 参数：

```tsx
import { useParams } from "@medusajs/admin-sdk"

const ProductDetailPage = () => {
  const params = useParams<{ id: string }>()

  return <div>Product ID: {params.id}</div>
}
```

---

## 布局组件

您可以使用布局组件来保持一致的外观：

```tsx
import { Layout } from "@medusajs/admin-sdk"

const MyPage = () => {
  return (
    <Layout>
      <Heading level="h1">My Page</Heading>
      {/* 页面内容 */}
    </Layout>
  )
}
```

---

## 示例：创建品牌管理页面

```tsx
import { defineUiRouteConfig } from "@medusajs/admin-sdk"
import { 
  Container, 
  Heading, 
  Button, 
  Table, 
  Card,
  Input,
  Dialog
} from "medusa-ui"
import { useAdmin } from "@medusajs/admin-sdk"
import { useState, useEffect } from "react"

const BrandManagementPage = () => {
  const { client } = useAdmin()
  const [brands, setBrands] = useState([])
  const [isDialogOpen, setIsDialogOpen] = useState(false)
  const [newBrandName, setNewBrandName] = useState("")

  useEffect(() => {
    fetchBrands()
  }, [client])

  const fetchBrands = async () => {
    const { data } = await client.custom.brands.list()
    setBrands(data)
  }

  const handleCreate = async () => {
    await client.custom.brands.create({ name: newBrandName })
    setNewBrandName("")
    setIsDialogOpen(false)
    fetchBrands()
  }

  return (
    <Container>
      <Heading level="h1">Brand Management</Heading>
      
      <Card>
        <Button 
          variant="primary" 
          onClick={() => setIsDialogOpen(true)}
        >
          Create Brand
        </Button>
        
        <Table>
          <Table.Header>
            <Table.Row>
              <Table.HeaderCell>ID</Table.HeaderCell>
              <Table.HeaderCell>Name</Table.HeaderCell>
              <Table.HeaderCell>Actions</Table.HeaderCell>
            </Table.Row>
          </Table.Header>
          <Table.Body>
            {brands.map(brand => (
              <Table.Row key={brand.id}>
                <Table.Cell>{brand.id}</Table.Cell>
                <Table.Cell>{brand.name}</Table.Cell>
                <Table.Cell>
                  <Button variant="outline">Edit</Button>
                  <Button variant="danger">Delete</Button>
                </Table.Cell>
              </Table.Row>
            ))}
          </Table.Body>
        </Table>
      </Card>

      <Dialog 
        open={isDialogOpen} 
        onClose={() => setIsDialogOpen(false)}
      >
        <Dialog.Title>Create Brand</Dialog.Title>
        <Input 
          label="Brand Name" 
          value={newBrandName}
          onChange={(e) => setNewBrandName(e.target.value)}
        />
        <Button onClick={handleCreate}>Create</Button>
      </Dialog>
    </Container>
  )
}

export const config = defineUiRouteConfig({
  route: "/brands",
  label: "Brands",
  icon: "Package",
})

export default BrandManagementPage
```

---

## 最佳实践

### 页面结构
- 使用 Container 组件包裹内容
- 保持页面布局一致
- 使用适当的间距

### 性能优化
- 懒加载组件
- 分页加载数据
- 使用 React.memo 优化渲染

### 错误处理
- 添加错误边界
- 处理 API 错误
- 显示友好的错误消息

---

## 下一步

了解如何自定义管理后台的国际化翻译。
