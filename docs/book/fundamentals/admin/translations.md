# 国际化翻译

在本章中，您将学习如何为 Medusa 管理后台添加多语言支持。

## 翻译系统概述

Medusa 管理后台使用 i18next 进行国际化。您可以添加新语言或自定义现有翻译。

## 添加翻译

### 步骤 1：创建翻译文件

在 `src/admin/translations` 目录中创建一个新的翻译文件：

```json
// src/admin/translations/zh.json
{
  "common": {
    "save": "保存",
    "cancel": "取消",
    "delete": "删除",
    "edit": "编辑",
    "create": "创建"
  },
  "products": {
    "title": "产品",
    "create": "创建产品",
    "edit": "编辑产品",
    "name": "产品名称",
    "price": "价格",
    "inventory": "库存"
  },
  "orders": {
    "title": "订单",
    "view": "查看订单",
    "status": "状态",
    "total": "总计"
  }
}
```

### 步骤 2：注册语言

在 `src/admin/index.ts` 中注册新语言：

```ts
import { registerTranslation } from "@medusajs/admin-sdk"
import zhTranslation from "./translations/zh.json"

registerTranslation("zh", zhTranslation)
```

---

## 使用翻译

### 在组件中使用

```tsx
import { useTranslation } from "@medusajs/admin-sdk"

const MyComponent = () => {
  const { t } = useTranslation()

  return (
    <div>
      <h1>{t("products.title")}</h1>
      <button>{t("common.save")}</button>
    </div>
  )
}
```

### 带参数的翻译

```json
{
  "products": {
    "count": "显示 {{count}} 个产品"
  }
}
```

```tsx
const { t } = useTranslation()

return <p>{t("products.count", { count: 10 })}</p>
```

### 复数形式

```json
{
  "cart": {
    "item": "商品",
    "item_plural": "商品"
  }
}
```

```tsx
const { t } = useTranslation()

return <p>{t("cart.item", { count: items.length })}</p>
```

---

## 翻译键命名规范

### 通用键
- `common.save` - 保存按钮
- `common.cancel` - 取消按钮
- `common.delete` - 删除按钮

### 模块特定键
- `products.title` - 产品页面标题
- `orders.status` - 订单状态标签
- `customers.name` - 客户名称字段

### 错误消息
- `errors.required` - 必填字段错误
- `errors.invalid_email` - 无效邮箱错误
- `errors.not_found` - 未找到错误

---

## 覆盖现有翻译

您可以覆盖默认翻译：

```json
// src/admin/translations/en.json
{
  "common": {
    "save": "Save Changes"
  }
}
```

只有指定的键会被覆盖，其他键保持默认值。

---

## 动态翻译

您可以动态加载翻译：

```ts
import { loadTranslation } from "@medusajs/admin-sdk"

const loadLanguage = async (lang: string) => {
  const translation = await import(`./translations/${lang}.json`)
  loadTranslation(lang, translation.default)
}
```

---

## 语言选择器

管理后台默认提供语言选择器。您可以自定义可用语言：

```ts
import { setAvailableLanguages } from "@medusajs/admin-sdk"

setAvailableLanguages([
  { code: "en", label: "English" },
  { code: "zh", label: "中文" },
  { code: "es", label: "Español" }
])
```

---

## 最佳实践

### 翻译文件组织
- 按模块组织翻译键
- 使用描述性的键名
- 保持翻译文件简洁

### 翻译质量
- 使用专业翻译服务
- 保持术语一致
- 测试翻译效果

### 性能优化
- 懒加载翻译文件
- 缓存已加载的翻译
- 使用代码分割

---

## 示例：添加法语翻译

```json
// src/admin/translations/fr.json
{
  "common": {
    "save": "Enregistrer",
    "cancel": "Annuler",
    "delete": "Supprimer",
    "edit": "Modifier",
    "create": "Créer"
  },
  "products": {
    "title": "Produits",
    "create": "Créer un produit",
    "edit": "Modifier le produit",
    "name": "Nom du produit",
    "price": "Prix",
    "inventory": "Inventaire"
  },
  "orders": {
    "title": "Commandes",
    "view": "Voir la commande",
    "status": "État",
    "total": "Total"
  }
}
```

```ts
// src/admin/index.ts
import { registerTranslation } from "@medusajs/admin-sdk"
import frTranslation from "./translations/fr.json"

registerTranslation("fr", frTranslation)
```

---

## 下一步

了解如何配置管理后台的路由和导航。
