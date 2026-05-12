# 商业模块

在本节文档中，您将找到与 Medusa 商业模块相关的指南和参考。

商业模块在其服务中提供特定商业领域的功能。当您安装 Medusa 应用时，所有商业模块都已开箱即用。Medusa 应用通过其核心 API 路由向客户端公开这些功能。

商业模块还定义了数据模型，代表数据库中的表。Medusa 框架和工具允许您扩展这些数据模型以添加自定义字段。

## 商业模块列表

### 核心模块

| 模块 | 描述 |
|------|------|
| **API Key Module** | 管理 API 密钥 |
| **Auth Module** | 身份认证和授权 |
| **Cart Module** | 购物车管理 |
| **Currency Module** | 货币管理 |
| **Customer Module** | 客户管理 |
| **Fulfillment Module** | 配送管理 |
| **Inventory Module** | 库存管理 |
| **Order Module** | 订单管理 |
| **Payment Module** | 支付管理 |
| **Pricing Module** | 价格管理 |
| **Product Module** | 产品管理 |
| **Promotion Module** | 促销管理 |
| **Region Module** | 区域管理 |
| **Sales Channel Module** | 销售渠道管理 |
| **Stock Location Module** | 库存位置管理 |
| **Store Module** | 商店设置 |
| **Tax Module** | 税务管理 |
| **Translation Module** | 翻译管理 |
| **User Module** | 用户管理 |

### 插件模块

| 模块 | 描述 |
|------|------|
| **Loyalty Module** | 忠诚度计划（插件） |
| **Store Credit Module** | 商店积分（插件） |

---

## 如何使用模块

商业模块可用于多种场景，包括：

- **Medusa 应用**：Medusa 应用预安装并配置了所有商业模块。其商业功能通过 REST API 公开。
- **Serverless 应用**：在 Serverless 应用（如 Next.js 应用）中使用商业模块，无需管理完整的电商系统。您可以通过 NPM 包安装在 Node.js 项目中使用。
- **Node.js 应用**：通过 NPM 安装在任何 Node.js 应用中使用商业模块。

---

## 模块隔离

每个商业模块都是独立的包，提供单个领域的功能。这种隔离设计有以下优势：

- **可扩展性**：可以独立更新和替换模块
- **可重用性**：模块可以在不同应用中重用
- **可测试性**：每个模块可以独立测试
- **性能优化**：只加载需要的模块

---

## 下一步

了解各个商业模块的详细信息，从 [产品模块](product.md) 开始。
