# 从 Medusa v1 到 v2：概念差异

在本章中，您将学习 Medusa v1 到 v2 之间概念的差异和变化。

## 本章内容

本章旨在帮助开发者通过理解两个版本之间的概念差异，从 Medusa v1 迁移到 v2。

本章将涵盖：

- 将项目从 Medusa v1 更新到 v2 的一般步骤。
- Medusa v1 和 v2 之间工具和插件的变化。
- v1 和 v2 之间概念和商业功能的高层次变化。

通过学习本章，您将了解项目中需要进行的一般更改，并提供每个主题的链接以了解更多信息。仅涵盖 v1 文档中记录的主题。

本章也适用于已经熟悉 Medusa v1 并想了解与 Medusa v2 主要区别的开发者。然而，它不涵盖 Medusa v2 中的所有新功能和改进概念。相反，强烈建议阅读本文档的其余部分来了解它们。

---

## 前提条件

### Node.js 版本

Medusa v1 支持 Node.js v16+，而 Medusa v2 需要 Node.js v20+。因此，如果您的 Node.js 版本较旧，请确保更新它。

有关更新 Node.js 版本的说明，请参考 [Node.js 文档](https://nodejs.org/en/docs/)。

### 新数据库

Medusa v2 对数据库进行了重大更改。因此，您现有的数据库将与 v2 项目的数据库不兼容。

如果您想保留产品目录，应该从管理后台导出产品，如 [v1 用户指南](https://docs.medusajs.com/v1/user-guide/products/export) 中所述。然后，您可以从 [Medusa 管理后台](../user-guide/products/import.md) 将它们导入到新的 v2 项目中。

对于其他数据类型，您可能需要通过自定义脚本手动迁移它们。[自定义 CLI 脚本](../../fundamentals/custom-cli-scripts.md) 对此可能有用。

---

## 如何从 Medusa v1 升级到 v2

在本节中，您将学习如何将 Medusa 项目从 v1 升级到 v2。

> **注意**
> 
> 要创建一个全新的 Medusa v2 项目，请查看 [安装章节](../../installation.md)。

> **警告**
> 
> 强烈建议在实际更新应用之前完整阅读本章，因为某些 v1 功能可能已在 v2 中删除或大幅更改。通过这样做，您将为迁移过程及其可行性制定更清晰的计划。

### 1. 更新 package.json 中的依赖项

第一步是更新 `package.json` 中的依赖项。

一个基本的 v2 项目在 `package.json` 中有以下依赖项：

```json
{
  "dependencies": {
    "@medusajs/admin-sdk": "2.8.2",
    "@medusajs/cli": "2.8.2",
    "@medusajs/framework": "2.8.2",
    "@medusajs/medusa": "2.8.2"
  },
  "devDependencies": {
    "@medusajs/test-utils": "2.8.2",
    "@swc/core": "1.5.7",
    "@swc/jest": "^0.2.36",
    "@types/jest": "^29.5.13",
    "@types/node": "^20.0.0",
    "@types/react": "^18.3.2",
    "@types/react-dom": "^18.2.25",
    "jest": "^29.7.0",
    "prop-types": "^15.8.1",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "ts-node": "^10.9.2",
    "typescript": "^5.6.2",
    "vite": "^5.2.11",
    "yalc": "^1.0.0-pre.53"
  }
}
```

主要变化是：

- 您需要安装以下 Medusa 包（所有这些包使用相同版本）：
    - `@medusajs/admin-sdk`
    - `@medusajs/cli`
    - `@medusajs/framework`
    - `@medusajs/medusa`
    - `@medusajs/test-utils`（作为开发依赖）
- 您需要安装以下额外的开发和测试包：
    - `@swc/core@1.5.7`
    - `@swc/jest@^0.2.36`
    - `@types/node@^20.0.0`
    - `jest@^29.7.0`
    - `ts-node@^10.9.2`
    - `typescript@^5.6.2`
    - `vite@^5.2.11`
    - `yalc@^1.0.0-pre.53`
- 其他包，如 `@types/react` 和 `@types/react-dom`，对于管理后台开发和 TypeScript 支持是必要的。

> **注意**
> 
> 请注意，Medusa 现在使用 MikroORM 而不是 TypeORM 来处理数据库功能。

完成后，运行以下命令安装新依赖：

```bash
npm install
```

> **Medusa 模块依赖**
> 
> 在 Medusa v1 中，您需要安装 Medusa 模块，如 Event、Product 或 Pricing 模块。
> 
> 这些模块现在开箱即用，您不需要单独安装或配置它们。

### 2. 更新 package.json 中的脚本

Medusa v2 对其 CLI 工具进行了更改和改进。因此，用以下脚本更新您的 `package.json`：

```json
{
  "scripts": {
    "build": "medusa build",
    "seed": "medusa exec ./src/scripts/seed.ts",
    "start": "medusa start",
    "dev": "medusa develop",
    "test:integration:http": "TEST_TYPE=integration:http NODE_OPTIONS=--experimental-vm-modules jest --silent=false --runInBand --forceExit",
    "test:integration:modules": "TEST_TYPE=integration:modules NODE_OPTIONS=--experimental-vm-modules jest --silent=false --runInBand --forceExit",
    "test:unit": "TEST_TYPE=unit NODE_OPTIONS=--experimental-vm-modules jest --silent --runInBand --forceExit"
  }
}
```

其中：

- `build`：为生产构建 Medusa 应用。
- `seed`：用初始数据填充数据库。
- `start`：在生产模式下启动 Medusa 服务器。
- `dev`：在开发模式下启动 Medusa 服务器。
- `test:integration:http`：运行 HTTP 集成测试。
- `test:integration:modules`：运行模块集成测试。
- `test:unit`：运行单元测试。

您将在本章后面了解 [CLI 工具的变化](#medusa-cli-changes)。您也可以参考以下文档了解这些变化：

- [Medusa CLI 参考](../resources/medusa-cli.md)
- [构建 Medusa 应用](../../build.md)
- [集成和模块测试](../../debugging-and-testing/testing-tools.md)。

### 3. TSConfig 更改

在 Medusa v1 中，您有多个 TSConfig 配置文件用于不同的自定义类型。例如，您有 `tsconfig.admin.json` 用于管理后台自定义，`tsconfig.server.json` 用于服务器自定义。

在 Medusa v2 中，您只需要一个 [根 tsconfig.json](https://github.com/medusajs/medusa-starter-default/blob/master/tsconfig.json) 文件。对于管理后台自定义，您创建一个 [src/admin/tsconfig.json 文件](https://github.com/medusajs/medusa-starter-default/blob/master/src/admin/tsconfig.json)。请参考这些链接获取推荐的配置。

### 4. 更新配置文件

在 Medusa v1 中，您在 `medusa-config.js` 文件中配置应用。Medusa v2 支持此文件作为 `medusa-config.ts`，因此请确保重命名它。

`medusa-config.ts` 现在导出使用 `defineConfig` 工具创建的配置。它还使用 [loadEnv](../../fundamentals/environment-variables.md) 工具根据当前环境加载环境变量。

例如，这是一个基本 Medusa v2 项目的配置文件：

```ts title="medusa-config.ts"
import { loadEnv, defineConfig } from "@medusajs/framework/utils"

loadEnv(process.env.NODE_ENV || "development", process.cwd())

module.exports = defineConfig({
  projectConfig: {
    databaseUrl: process.env.DATABASE_URL,
    http: {
      storeCors: process.env.STORE_CORS!,
      adminCors: process.env.ADMIN_CORS!,
      authCors: process.env.AUTH_CORS!,
      jwtSecret: process.env.JWT_SECRET || "supersecret",
      cookieSecret: process.env.COOKIE_SECRET || "supersecret",
    },
  },
})
```

您可以在 [Medusa 配置](../../configurations/medusa-config.md) 章节中参考完整的配置列表。下表突出显示了 v1 和 v2 之间的主要变化：

| Medusa v1 | Medusa v2 |
|-----------|-----------|
| `projectConfig.store_cors` | `projectConfig.http.storeCors` |
| `projectConfig.admin_cors` | `projectConfig.http.adminCors` |
| `projectConfig.auth_cors` | `projectConfig.http.authCors` |
| `projectConfig.cookie_secret` | `projectConfig.http.cookieSecret` |
| `projectConfig.jwt_secret` | `projectConfig.http.jwtSecret` |
| `projectConfig.database_database` | `projectConfig.databaseName` |
| `projectConfig.database_url` | `projectConfig.databaseUrl` |
| `projectConfig.database_schema` | `projectConfig.databaseSchema` |
| `projectConfig.database_logging` | `projectConfig.databaseLogging` |
| `projectConfig.database_extra` | `projectConfig.databaseDriverOptions` |
| `projectConfig.database_driver_options` | `projectConfig.databaseDriverOptions` |
| `projectConfig.redis_url` | `projectConfig.redisUrl` |
| `projectConfig.redis_prefix` | `projectConfig.redisPrefix` |
| `projectConfig.redis_options` | `projectConfig.redisOptions` |
| `projectConfig.session_options` | `projectConfig.sessionOptions` |
| `projectConfig.http_compression` | `projectConfig.http.compression` |
| `projectConfig.jobs_batch_size` | 不再支持 |
| `projectConfig.worker_mode` | `projectConfig.workerMode` |
| `modules` | 模块数组 |

#### 插件更改

虽然 `plugins` 配置没有改变，但 Medusa v1 中可用的插件与 Medusa v2 不兼容。这些将在后面的 [插件更改](#plugin-changes) 部分中介绍。

#### 模块更改

在 Medusa v1 中，您必须配置像库存、库存位置、定价和产品等模块。这些模块现在开箱即用，您不需要单独安装或配置它们。

对于缓存和事件模块，请参考 [Redis 缓存模块提供商](../resources/infrastructure-modules/caching/providers/redis.md) 和 [Redis 事件模块](../resources/infrastructure-modules/event/redis.md) 文档，了解如何在 v2 中配置它们（如果您在 v1 中配置了它们）。

#### 功能标志

一些功能（如产品类别和含税定价）在功能标志后面被禁用。

所有这些功能现在都开箱即用。因此，您不再需要在配置文件中启用它们。

#### 管理后台配置

在 v1 中，管理后台作为插件安装并带有配置。在 v2 中，Medusa 管理后台开箱即用，具有不同的配置。

[Medusa 管理后台更改](#medusa-admin-changes) 部分涵盖了 Medusa 管理后台配置和自定义的更改。

### 5. 设置新数据库

现在您已经更新了依赖项和配置文件，需要为 v2 项目设置数据库。

这不会考虑 v1 项目中的实体和数据自定义，因为您仍然需要更改这些。相反，它只会为 v2 项目创建数据库和表。

首先，将数据库环境变量更改为以下内容：

```bash
DATABASE_URL=postgres://localhost/$DB_NAME
DB_NAME=medusa-v2
```

您可以将 `medusa-v2` 更改为任何您喜欢的数据库名称。

然后，运行以下命令创建数据库和表：

```bash
npx medusa db:setup
```

此命令将为您的 v2 项目创建数据库和表。

之后，您可以使用 `dev` 命令启动 Medusa 应用。请注意，如果您需要进行本指南其余部分涵盖的实现更改，可能会出现错误，因此最好在完成 v2 迁移过程后再启动 Medusa 应用。

### (可选) 6. 使用演示数据填充

如果您想用演示数据填充 Medusa v2 项目，可以将 [此文件](https://github.com/medusajs/medusa-starter-default/blob/master/src/scripts/seed.ts) 的内容复制到您的 `src/scripts/seed.ts` 文件中。

然后，运行以下命令填充数据库：

```bash
npm run seed
```

这将用演示数据填充您的数据库。

---

## Medusa 管理后台更改

在本节中，您将学习 v1 和 v2 之间 Medusa 管理后台的变化。

> **注意**
> 
> 本节不涵盖与 Medusa 管理后台自定义相关的更改。这些将在后面的 [管理后台自定义更改](#admin-customization-changes) 部分中介绍。

Medusa 管理后台现在开箱即用。它使用 [Vite v5](https://vite.dev/) 构建，默认情况下在启动 Medusa 应用时运行在 `http://localhost:9000/app`。

### 管理后台配置

您以前在 Medusa v1 中将管理后台作为插件添加时配置它。

在 Medusa v2 中，您在 `medusa-config.ts` 的 `defineConfig` 工具中配置 Medusa 管理后台。`defineConfig` 接受一个 `admin` 属性来配置 Medusa 管理后台：

```ts title="medusa-config.ts"
module.exports = defineConfig({
  // ...
  admin: {
    // admin options...
  },
})
```

您可以参考 [Medusa 配置](../../configurations/medusa-config.md) 章节了解所有管理后台配置。下表突出显示了 v1 和 v2 之间的主要变化：

| Medusa v1 | Medusa v2 |
|-----------|-----------|
| `serve` | `admin.disable` |
| `autoRebuild` | 不再支持。Medusa 管理后台在运行 `medusa build` 命令时始终构建。 |
| `backend` | `admin.backendUrl` |
| `outDir` | 不再支持。Medusa 管理后台现在构建在 `.medusa/server/public/admin` 目录中。在 [构建](../../build.md) 章节中了解更多信息。 |
| `develop` 选项 | 不再支持。`admin.vite` 属性可用于实现类似结果。 |

### 管理后台 Webpack 配置

在 v1 中，您可以修改管理后台的 Webpack 配置。

由于 Medusa 管理后台现在使用 Vite 构建，您可以使用 `admin.vite` 配置修改 Vite 配置。在 [Medusa 配置](../../configurations/medusa-config.md) 章节中了解更多信息。

### 管理后台 CLI 工具

在 Medusa v1 中，您使用 `medusa-admin` CLI 工具来构建和运行管理后台。

在 Medusa v2 中，Medusa 管理后台没有 CLI 工具。相反，运行 `medusa build` 和 `medusa develop` 分别构建和运行 Medusa 管理后台。

此外，您可以使用 `--admin-only` 选项单独构建 Medusa 管理后台。在 [构建 Medusa 应用](../../build.md) 章节中了解更多信息。

---

## Medusa CLI 更改

v2 的 Medusa CLI 现在位于 `@medusajs/cli` 包中。但是，您不需要全局安装它。您可以在 Medusa 项目中使用 `npx medusa`、`yarn medusa` 或 `pnpm medusa`。

有关命令和选项的完整列表，请参考 [Medusa CLI 参考](../resources/medusa-cli.md)。下表突出显示了 v1 和 v2 之间的主要变化：

| Medusa v1 | Medusa v2 |
|-----------|-----------|
| `migrations run` | `db:migrate` |
| `migrations revert` | `db:rollback`。但是，此命令还原特定模块的迁移，而不是所有迁移。 |
| `migrations show` | 不再支持 |
| `seed` | 不再支持。但是，您可以创建 [自定义 CLI 脚本](../../fundamentals/custom-cli-scripts.md) 并在其中 [填充数据](../../fundamentals/custom-cli-scripts/seed-data.md)。 |
| `start-cluster` | `start --cluster <number>` |

---

## 插件更改

Medusa v2 支持与 Medusa v1 类似的插件，但在用法、开发和配置方面有变化。

在 Medusa v1 中，您创建包含自定义功能的插件，如集成第三方提供商的服务、自定义 API 路由等。

在 Medusa v2 中，插件可以包含自定义功能，如集成第三方提供商的模块、自定义 API 路由、工作流等。插件开发体验也得到了改进，以解决开发人员在 v1 中面临的重大痛点。

请参考 [插件](../../fundamentals/plugins.md) 章节了解更多关于 Medusa v2 中插件的信息。

本节其余部分将介绍 v1 和 v2 之间插件的一些主要变化。

### Medusa 插件替代方案

在 v1 中，Medusa 提供了一组您可以在项目中使用的插件。例如，Stripe 和 SendGrid 插件。

在 v2 中，其中一些插件现在作为模块提供商开箱即用。例如，Stripe 和 SendGrid 模块提供商。其他插件可能不再可用，但您仍然可以找到创建它们的指南。

下表突出显示了 Medusa v1 插件的替代方案：

| Medusa v1 | v2 替代方案 |
|-----------|-------------|
| Algolia | [指南](../resources/integrations/guides/algolia.md) |
| Brightpearl | 不可用，但您可以遵循 [ERP 指南](../resources/recipes/erp.md)。 |
| Contenful | [指南](../resources/integrations/guides/contentful.md) |
| Discount Generator | 不可用，但您可以将其构建 [为模块](../../fundamentals/modules.md)。 |
| IP Lookup | 不可用，但您可以将其构建 [为模块](../../fundamentals/modules.md)。 |
| Klarna | 不可用，但您可以将其集成为 [支付模块提供商](../resources/references/payment/provider.md)。 |
| Local File | [本地文件模块提供商](../resources/infrastructure-modules/file/local.md)。 |
| Mailchimp | [指南](../resources/integrations/guides/mailchimp.md) |
| MinIO | [S3（兼容 API）文件模块提供商](../resources/infrastructure-modules/file/s3.md) |
| MeiliSearch | 不可用，但您可以在 [模块中集成它](../../fundamentals/modules.md)。 |
| PayPal | 不可用，但您可以将其集成为 [支付模块提供商](../resources/references/payment/provider.md)。 |
| Restock Notification | [指南](../resources/recipes/commerce-automation/restock-notification.md) |
| S3 | [S3（兼容 API）文件模块提供商](../resources/infrastructure-modules/file/s3.md) |
| Segment | [指南](../resources/integrations/guides/segment.md) |
| SendGrid | [SendGrid 模块提供商](../resources/infrastructure-modules/notification/sendgrid.md) |
| Shopify | 不可用，但您可以将其构建 [为模块](../../fundamentals/modules.md)。 |
| Slack | [指南](../resources/integrations/guides/slack.md) |
| Spaces (DigitalOcean) | [S3（兼容 API）文件模块提供商](../resources/infrastructure-modules/file/s3.md)。 |
| Strapi | 不可用，但您可以在 [模块中集成它](../../fundamentals/modules.md)。 |
| Stripe | [Stripe 支付模块提供商](../resources/commerce-modules/payment/payment-provider/stripe.md) |
| Twilio | [指南](../resources/how-to-tutorials/tutorials/phone-auth.md) |
| Wishlist | [指南](../resources/plugins/guides/wishlist.md) |

您也可以在 [集成](https://medusajs.com/integrations/) 页面中找到 Medusa 和社区集成。

### 插件选项

与 Medusa v1 类似，您可以在 Medusa v2 中向插件传递选项。

但是，插件选项现在仅传递给在插件中创建的模块和模块提供商。

因此，如果您以前在插件的订阅者中访问选项，例如，现在不可能了。您需要在模块或模块提供商中访问选项，然后在插件的订阅者中使用其服务。

例如，以下是在 v2 中如何在插件的订阅者中访问选项：

```ts title="src/subscribers/order-placed.ts"
import { SubscriberArgs, type SubscriberConfig } from "@medusajs/framework"

export default async function orderPlacedHandler({
  event: { data },
  container,
}: SubscriberArgs<{ id: string }>) {
  const customModuleService = container.resolve("custom")

  const options = customModuleService.getOptions()

  // 在您的逻辑中使用选项...
}

export const config: SubscriberConfig = {
  event: `order.placed`,
}
```

在 [创建插件](../../fundamentals/plugins/create.md) 章节中了解更多信息。

#### enableUI 选项

v1 中的插件接受 `enableUI` 选项来配置是否应该显示插件的管理后台自定义。

在 v2 中，不再支持此选项。插件中的所有管理后台自定义将在 Medusa 管理后台中显示。

---

## 工具更改

本节涵盖 Medusa v1 中可用工具的更改。

| Medusa v1 | Medusa v2 |
|-----------|-----------|
| JS Client | [JS SDK](../resources/js-sdk.md) |
| Medusa React | 不再支持。相反，您可以 [将 JS SDK 与 Tanstack Query 一起使用](../resources/js-sdk.md) 或类似方法。 |
| Next.js Starter Template | [Next.js Starter Storefront](../resources/nextjs-starter.md)。为了支持 v2 商业更改，可能需要进行大量更改。 |
| Medusa Dev CLI | 不再支持。 |
