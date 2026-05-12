# 管理可发布 API 密钥

在本指南中，您将学习如何在 Medusa 管理后台中创建和管理可发布 API 密钥。

> **注意**
> 
> 本指南主要适用于为 Medusa 应用构建自定义功能的开发人员和技术团队。

## 什么是可发布 API 密钥？

可发布 API 密钥是限定于一个或多个销售渠道的客户端密钥。当您构建店面时，您必须在请求头中传递可发布 API 密钥，指示要限定请求范围的销售渠道。这会影响检索到的产品、可用库存数量和其他数据。

要了解如何在请求头中传递可发布 API 密钥，请参考[API 参考](!api!/store#publishable-api-key)。

---

## 查看可发布 API 密钥

要在 Medusa 管理后台中查看可发布 API 密钥，进入"设置" → "可发布 API 密钥"。

在这里，您可以看到商店中设置的所有可发布 API 密钥列表。您还可以搜索、筛选和排序 API 密钥，以找到所需的密钥。

![可发布 API 密钥列表](https://res.cloudinary.com/dza7lstvk/image/upload/v1740489989/User%20Guide/Screenshot_2025-02-25_at_3.26.09_PM_xmpxdw.png)

---

## 创建可发布 API 密钥

要创建新的可发布 API 密钥：

1. 进入"设置" → "可发布 API 密钥"。
2. 点击主部分标题中的"创建"按钮。
3. 在打开的表单中，输入可发布 API 密钥的标题。
4. 完成后，点击"保存"按钮。

![创建可发布 API 密钥表单](https://res.cloudinary.com/dza7lstvk/image/upload/v1740490166/User%20Guide/Screenshot_2025-02-25_at_3.28.44_PM_aosbhw.png)

---

## 查看可发布 API 密钥详情

要查看可发布 API 密钥的详情：

1. 进入"设置" → "可发布 API 密钥"。
2. 点击列表中的可发布 API 密钥。

这将打开可发布 API 密钥的详情页面，您也可以在其中管理 API 密钥。

![可发布 API 密钥详情页面](https://res.cloudinary.com/dza7lstvk/image/upload/v1740490244/User%20Guide/Screenshot_2025-02-25_at_3.30.35_PM_bgcl23.png)

### 可发布 API 密钥状态

您可以在详情页面第一部分的标题中看到可发布 API 密钥的状态。可发布 API 密钥的状态可以是：

| 状态 | 描述 |
|------|------|
| 活跃 | API 密钥处于活跃状态，可以在请求中使用。 |
| 已撤销 | API 密钥已被撤销，不能在请求中使用。 |

---

## 复制可发布 API 密钥

要复制可发布 API 密钥：

1. 进入可发布 API 密钥的详情页面。
2. 在第一部分中，点击截断的密钥将其复制到剪贴板。

![复制可发布 API 密钥](https://res.cloudinary.com/dza7lstvk/image/upload/v1740500116/User%20Guide/Screenshot_2025-02-25_at_6.14.15_PM_muwq9e.png)

---

## 编辑可发布 API 密钥

要编辑可发布 API 密钥：

1. 进入可发布 API 密钥的详情页面。
2. 点击第一部分标题中的 ⋯。
3. 从下拉菜单中选择"编辑"。
4. 在打开的侧边窗口中，您可以编辑可发布 API 密钥的标题。
5. 完成后，点击"保存"按钮。

![编辑可发布 API 密钥表单](https://res.cloudinary.com/dza7lstvk/image/upload/v1740490481/User%20Guide/Screenshot_2025-02-25_at_3.34.28_PM_hxppxj.png)

---

## 管理可发布 API 密钥的销售渠道

您可以在其详情页面中管理可发布 API 密钥的销售渠道。通过将销售渠道添加到可发布 API 密钥，它将成为使用该密钥发出的请求的范围的一部分。

### 添加销售渠道

要向可发布 API 密钥添加销售渠道：

1. 进入可发布 API 密钥的详情页面。
2. 点击"销售渠道"部分标题中的"添加"按钮。
3. 在打开的列表中，勾选要添加到 API 密钥的销售渠道。
4. 完成后，点击"保存"按钮。

![添加销售渠道表单](https://res.cloudinary.com/dza7lstvk/image/upload/v1740490636/User%20Guide/Screenshot_2025-02-25_at_3.37.05_PM_ontnzy.png)

### 移除销售渠道

要从可发布 API 密钥中移除销售渠道：

1. 进入可发布 API 密钥的详情页面。
2. 在"销售渠道"部分中，勾选要移除的销售渠道旁边的复选框。
3. 按 <kbd>R</kbd> 键或点击页面底部中央的"移除"按钮。
4. 点击"继续"按钮确认移除销售渠道。

![从可发布 API 密钥移除销售渠道](https://res.cloudinary.com/dza7lstvk/image/upload/v1740490931/User%20Guide/Screenshot_2025-02-25_at_3.38.41_PM_pmlbqk.png)

---

## 撤销可发布 API 密钥

> **警告**
> 
> 撤销可发布 API 密钥是不可逆转的。撤销后，您无法在请求中使用该密钥或重新激活它。

要撤销可发布 API 密钥：

1. 进入可发布 API 密钥的详情页面。
2. 点击第一部分标题中的 ⋯。
3. 从下拉菜单中选择"撤销 API 密钥"。
4. 在弹出窗口中点击"撤销 API 密钥"按钮确认撤销 API 密钥。

---

## 删除可发布 API 密钥

> **警告**
> 
> 删除可发布 API 密钥是不可逆转的。

您只能在[撤销](#revoke-publishable-api-key)后删除可发布 API 密钥。要删除可发布 API 密钥：

1. 进入可发布 API 密钥的详情页面。
2. 点击第一部分标题中的 ⋯。
3. 从下拉菜单中选择"删除"。
4. 在弹出窗口中点击"删除"按钮确认删除 API 密钥。