# 导入产品

本文档将指导您如何将产品导入到您的 Medusa 商店中。

## 从 CSV 文件导入产品

如果您正在从其他电商平台迁移，或者从 Medusa v1 迁移，您可以使用 CSV 文件将产品导入到 Medusa 中。

当您导入 CSV 文件时，Medusa 将根据您上传的 CSV 文件创建或更新产品。

### CSV 文件格式

在导入表单中，您可以下载模板 CSV 文件来查看导入所需的格式。

#### CSV 文件行

CSV 文件中的每一行代表要创建或更新的产品变体。因此，如果一个产品有多个变体，每个变体在 CSV 文件中都有自己的行。

例如，一个有两个变体（红色和蓝色）的产品在 CSV 文件中将有两行，一行用于红色变体，一行用于蓝色变体。

#### CSV 文件列

CSV 文件中的列包含产品变体及其关联产品的详细信息。CSV 文件可以包含以下列：

| 列 | 描述 |
|----|------|
| `Product Id` | 要更新的现有产品的 ID。如果提供，不需要其他列。 |
| `Product Handle` | 用于商店前端产品 URL 的唯一标识符。它允许您创建人类可读的产品 URL。句柄必须在所有产品中唯一，并且只能包含小写字母、数字和连字符（`-`）。如果未指定，Medusa 将从标题自动生成句柄。 |
| `Product Title` | 产品的标题。如果不提供 `Product Id`，这是唯一必填字段。 |
| `Product Status` | 产品的状态。可以是 `draft`（默认）、`published`、`proposed` 或 `rejected`。 |
| `Product Description` | 产品的描述。 |
| `Product Subtitle` | 产品的副标题。 |
| `Product External Id` | 产品在外部系统（如 ERP）中的 ID。 |
| `Product Thumbnail` | 产品缩略图的 URL。 |
| `Product Collection Id` | 产品所属集合的 ID。 |
| `Product Type Id` | 产品类型的 ID。 |
| `Product Category *` | 产品分类的 ID，其中 `*` 是分类的编号，允许添加多个分类。例如，`Product Category 1`。 |
| `Product Discountable` | 产品是否可折扣。可以是 `true` 或 `false`。 |
| `Product Height` | 产品的高度。 |
| `Product Hs Code` | 产品的协调制度（HS）代码。 |
| `Product Image *` | 产品图片的 URL，其中 `*` 是图片的编号，允许添加多个图片。例如，`Product Image 1`。 |
| `Product Length` | 产品的长度。 |
| `Product Material` | 产品的材质。 |
| `Product Mid Code` | 产品的制造商识别号码（MID）。 |
| `Product Origin Country` | 产品的原产国。 |
| `Product Tag *` | 产品标签的 ID，其中 `*` 是标签的编号，允许添加多个标签。例如，`Product Tag 1`。 |
| `Product Sales Channel *` | 产品可用的销售渠道的 ID，其中 `*` 是销售渠道的编号，允许添加多个销售渠道。例如，`Product Sales Channel 1`。 |
| `Product Weight` | 产品的重量。 |
| `Product Width` | 产品的宽度。 |
| `Variant Id` | 要更新的现有变体的 ID。变体必须属于 `Product Id` 列中指定的产品。如果提供，不需要其他变体相关列。 |
| `Variant Title` | 变体的标题。 |
| `Variant Sku` | 变体的 SKU。 |
| `Variant Upc` | 变体的 UPC。 |
| `Variant Ean` | 变体的 EAN。 |
| `Variant Hs Code` | 变体的协调制度（HS）代码。 |
| `Variant Mid Code` | 变体的制造商识别号码（MID）。 |
| `Variant Manage Inventory` | Medusa 是否管理变体的库存。可以是 `true` 或 `false`。 |
| `Variant Allow Backorder` | 变体是否允许预订。可以是 `true` 或 `false`。 |
| `Variant Barcode` | 变体的条形码。 |
| `Variant Height` | 变体的高度。 |
| `Variant Length` | 变体的长度。 |
| `Variant Material` | 变体的材质。 |
| `Variant Metadata` | 变体的元数据。 |
| `Variant Option * Name` | 变体选项的名称，其中 `*` 是选项的编号。例如，`Variant Option 1 Name`。 |
| `Variant Option * Value` | 变体选项的值，其中 `*` 是选项的编号。例如，`Variant Option 1 Value`。 |
| `Variant Origin Country` | 变体的原产国。 |
| `Variant Price *` | 变体在某种货币中的价格，其中 `*` 是货币的 ISO 代码。例如，`Variant Price USD`。 |
| `Variant Price [X] Y` | 变体在某个区域中的价格，其中 `X` 是区域名称，`Y` 是区域的 ISO 货币代码。例如，`Variant Price Europe [EUR]`。 |
| `Variant Variant Rank` | 变体在其同级中的排名。可以是 `0` 或更高。 |
| `Variant Weight` | 变体的重量。 |
| `Variant Width` | 变体的宽度。 |
| `Shipping Profile Id` | 产品所属配送配置文件的 ID。 |

---

## 导入产品列表

**前提条件**：
- 一个要导入的 CSV 文件。

要导入产品：

1. 转到「产品」页面。
2. 点击主部分标题中的「导入」按钮。
3. 在侧边窗口中：
    1. 如果您不确定 CSV 文件的格式，可以下载模板 CSV 文件。
    2. 要上传要导入产品的 CSV 文件，可以将文件拖放到上传区域，或点击该区域打开文件选择器。
    3. 上传 CSV 文件后：
        1. 检查要创建或更新的产品数量。
        2. 要删除上传的文件，请点击省略号图标，然后从下拉菜单中选择「删除」。
4. 完成后，点击「导入」按钮。

![导入产品表单](https://res.cloudinary.com/dza7lstvk/image/upload/v1739878759/User%20Guide/Screenshot_2025-02-18_at_1.39.01_PM_ctovne.png)

这将启动导入过程，可能需要一些时间。

### 检查导入状态

要检查导入是进行中、已完成还是失败：

1. 点击页面标题中的通知图标。
2. 找到产品导入项，它应该是列表中的最新项。

导入项上的文本将说明导入的当前状态。

### 排查导入错误

如果导入失败（无论是在 CSV 文件解析期间还是导入过程中），请确保：

1. [存储集成](!resources!/infrastructure-modules/file) 在您的 Medusa 应用中正确设置。
2. CSV 文件遵循[所需格式](#csv-file-format)。
3. CSV 文件中提供的所有 ID（如集合、分类、标签、销售渠道、配送配置文件等）都存在于您的 Medusa 应用中。

您也可以参考 Medusa 应用的服务器日志获取有关错误的更多信息。

> **云用户？**
>
> 在[日志指南](!cloud!/logs)中了解更多关于故障排除的信息。