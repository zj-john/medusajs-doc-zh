# 客户模块

在本节文档中，您将找到学习客户模块以及如何在应用中使用它的资源。

Medusa 通过客户模块提供开箱即用的客户相关功能。客户模块是一个独立的包，提供客户领域的功能。

## 客户功能

- **客户管理**：创建、更新和删除客户
- **客户认证**：处理客户注册和登录
- **客户组**：管理客户组
- **客户地址**：管理客户地址
- **客户偏好**：存储客户偏好设置
- **客户奖励**：管理客户奖励和积分

---

## 客户管理

### 创建客户

```ts
import { Modules } from "@medusajs/framework/utils"

const customerService = container.resolve(Modules.CUSTOMER)

const customer = await customerService.createCustomers({
  email: "customer@example.com",
  first_name: "John",
  last_name: "Doe",
  password: "secure123",
})
```

### 更新客户

```ts
const updatedCustomer = await customerService.updateCustomer(customer.id, {
  first_name: "Johnny",
  metadata: {
    newsletter: true,
  },
})
```

### 获取客户

```ts
const customer = await customerService.retrieve(customer.id, {
  relations: ["addresses", "customer_groups"],
})
```

---

## 客户认证

### 客户登录

```ts
const session = await customerService.authenticate({
  email: "customer@example.com",
  password: "secure123",
})
```

### 客户注册

```ts
const customer = await customerService.register({
  email: "new@example.com",
  password: "newpassword",
  first_name: "Jane",
  last_name: "Smith",
})
```

### 密码重置

```ts
await customerService.generateResetPasswordToken("customer@example.com")
```

---

## 客户组

### 创建客户组

```ts
const group = await customerService.createCustomerGroups({
  name: "VIP Customers",
  description: "Special group for VIP customers",
})
```

### 添加客户到组

```ts
await customerService.addCustomerToGroup(customer.id, group.id)
```

### 从组中移除客户

```ts
await customerService.removeCustomerFromGroup(customer.id, group.id)
```

---

## 客户地址

### 创建地址

```ts
const address = await customerService.createAddress(customer.id, {
  first_name: "John",
  last_name: "Doe",
  address_1: "123 Main St",
  city: "New York",
  country_code: "US",
  postal_code: "10001",
})
```

### 更新地址

```ts
const updatedAddress = await customerService.updateAddress(customer.id, address.id, {
  address_1: "456 Oak Ave",
})
```

### 删除地址

```ts
await customerService.deleteAddress(customer.id, address.id)
```

---

## 客户事件

| 事件 | 描述 |
|------|------|
| `customer.created` | 客户创建时 |
| `customer.updated` | 客户更新时 |
| `customer.deleted` | 客户删除时 |
| `customer.password_reset` | 密码重置时 |
| `customer.group_added` | 添加到客户组时 |

---

## 最佳实践

1. **客户细分**：使用客户组对客户进行细分
2. **个性化体验**：基于客户偏好提供个性化体验
3. **数据保护**：遵守数据保护法规
4. **定期清理**：定期清理不活跃客户
