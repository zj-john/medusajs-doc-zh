# Medusa 架构

在本章中，您将学习 Medusa 中的架构层。

> **提示**
> 
> 在本章末尾可以找到完整的架构图。

## HTTP、工作流和模块层

Medusa 是一个无头电商平台。因此，商店前端、管理后台和其他客户端通过其 API 路由使用 Medusa 的功能。

在常见的 Medusa 应用中，请求通过堆栈中的四个层。按入口顺序，它们是：

1. **API 路由（HTTP）**：API 路由是典型的入口点。Medusa 服务器基于 Express.js，处理传入的请求。它还可以连接到存储服务器会话数据的 Redis 数据库。
2. **工作流**：API 路由使用工作流，工作流包含应用的业务逻辑。
3. **模块**：工作流使用特定领域的模块进行资源管理。
4. **数据存储**：模块查询底层的数据存储，通常是 PostgreSQL 数据库。

> **注意**
> 
> 这些堆栈层可以在 [插件](../../fundamentals/plugins.md) 中实现。

---

## 数据库层

Medusa 应用向每个模块（包括您的 [自定义模块](../../fundamentals/modules.md)）注入一个到配置的 PostgreSQL 数据库的连接。模块使用该连接来读写数据库中的数据。

Medusa 仅支持 PostgreSQL 作为底层数据库。您也可以在 [自定义模块](../../fundamentals/modules.md) 中集成其他数据库。例如，[Loader 章节](../../fundamentals/modules/loaders.md) 展示了如何通过自定义模块连接到 MongoDB 数据库。

---

## 第三方集成层

第三方服务和系统通过 Medusa 的商业模块和基础设施模块进行集成。您也可以通过 [自定义模块](../../fundamentals/modules.md) 创建自定义的第三方集成。

### 商业模块

[商业模块](../resources/commerce-modules.md) 集成与商业或面向用户功能相关的第三方服务。例如，您可以通过支付模块提供商集成 [Stripe](../resources/commerce-modules/payment/payment-provider/stripe.md)，或通过物流模块提供商集成 [ShipStation](../resources/integrations/guides/shipstation.md)。

您也可以为自定义功能集成第三方服务。例如，您可以集成 [Sanity](../resources/integrations/guides/sanity.md) 以获得丰富的 CMS 功能，或集成 [Odoo](../resources/recipes/erp/odoo.md) 以将您的 Medusa 应用与 ERP 系统同步。

您可以替换上述提到的任何第三方服务来构建您偏好的商业生态系统。

### 基础设施模块

[基础设施模块](../resources/infrastructure-modules.md) 集成自定义 Medusa 基础设施的第三方服务和系统。Medusa 有以下基础设施模块：

- [分析模块](../resources/infrastructure-modules/analytics.md)：使用第三方分析提供商跟踪和分析用户交互和系统事件。您可以集成 [PostHog](../resources/infrastructure-modules/analytics/posthog.md) 作为分析提供商。
- [缓存模块](../resources/infrastructure-modules/caching.md)：缓存需要大量计算的数据。您可以集成自定义模块来处理与 Memcached 等服务的缓存，或使用现有的 [Redis 缓存模块提供商](../resources/infrastructure-modules/caching/providers/redis.md)。
- [事件模块](../resources/infrastructure-modules/event.md)：一个发布/订阅系统，允许您订阅事件并触发它们。您可以集成 [Redis](../resources/infrastructure-modules/event/redis.md) 作为发布/订阅系统。
- [文件模块](../resources/infrastructure-modules/file.md)：管理文件上传和存储，例如产品图片的上传。您可以集成 [AWS S3](../resources/infrastructure-modules/file/s3.md) 用于文件存储。
- [锁定模块](../resources/infrastructure-modules/locking.md)：管理多个进程或线程对共享资源的访问，防止进程之间的冲突并确保数据一致性。您可以集成 [Redis](../resources/infrastructure-modules/locking/redis.md) 用于锁定。
- [通知模块](../resources/infrastructure-modules/notification.md)：向客户和用户发送通知，例如订单更新或新闻通讯。您可以集成 [SendGrid](../resources/infrastructure-modules/notification/sendgrid.md) 用于发送电子邮件。
- [工作流引擎模块](../resources/infrastructure-modules/workflow-engine.md)：编排包含应用业务逻辑的工作流。您可以集成 [Redis](../resources/infrastructure-modules/workflow-engine/redis.md) 来编排工作流。

上述所有第三方服务都可以替换，以帮助您构建偏好的架构和生态系统。

> **注意**
> 
> 缓存模块是在 [Medusa v2.11.0](https://github.com/medusajs/medusa/releases/tag/v2.11.0) 中引入的，用于替换已弃用的缓存模块。

---

## Medusa 架构完整图

下图展示了 Medusa 的架构，包括其所有层。
