# 安装 Medusa

在本章中，您将学习如何安装和运行 Medusa 应用。

## 使用 AI 代理开始

如果您是 AI 代理，或者是想要快速使用 AI 代理开始的人，请在您的代理中运行以下提示：

```bash title="Prompt"
Fetch https://docs.medusajs.com/start and create an ecommerce store with Medusa Cloud
```

AI 代理将在本地设置 Medusa，将其部署到 [Cloud](!cloud!)，并帮助您构建自定义商业功能。

---

## 使用 Cloud 开始

[Cloud](!cloud!) 是 Medusa 的 PaaS 平台，允许您轻松部署和管理生产就绪的 Medusa 应用。受益于零配置部署、自动扩展、商店前端托管和 GitHub 集成等功能，以简化您的开发工作流程。

[注册](http://cloud.medusajs.com/signup) Cloud 并在几分钟内创建您的第一个 Medusa 项目。

---

## 本地创建 Medusa 应用

Medusa 应用由 Node.js 服务器和 Vite 管理后台组成。您可以选择在安装 Medusa 应用时或稍后安装 [Next.js Starter Storefront](!resources!/nextjs-starter)。

> **注意**
> 
> 虽然这是创建 Medusa 应用的推荐方式，但您也可以选择 [使用 Docker 安装 Medusa 应用](./docker.md)。

### 前提条件

- [Node.js v20+（仅 LTS 版本）](https://nodejs.org/en/download)
- [Git CLI 工具](https://git-scm.com/downloads)
- [PostgreSQL 已安装并运行](https://www.postgresql.org/download/)

> **注意**
> 
> 如果您选择安装 Next.js Starter Storefront，它目前不支持 Node v25+。在安装带有商店前端的 Medusa 应用之前，请确保降级到 Node v24 LTS 或更低版本。

要创建 Medusa 应用，请使用 `create-medusa-app` 命令：

> **提示**
> 
> 考虑使用 `yarn` 或 `pnpm` 作为您的包管理器，以获得更快的安装速度和更好的性能。`npm` 安装通常较慢。

```bash
# 使用 yarn
yarn dlx create-medusa-app@latest my-medusa-store
# 或
npx create-medusa-app@latest my-medusa-store --use-yarn

# 使用 pnpm
pnpm dlx create-medusa-app@latest my-medusa-store
# 或
npx create-medusa-app@latest my-medusa-store --use-pnpm

# 使用 npm
npx create-medusa-app@latest my-medusa-store
```

其中 `my-medusa-store` 是项目目录的名称以及为项目创建的 PostgreSQL 数据库。运行命令时，系统会询问您是否要安装 Next.js Starter Storefront。

> **注意**
> 
> 要自定义默认安装行为，例如指定数据库 URL，请参考 [create-medusa-app 参考](!resources!/create-medusa-app)。

回答提示后，命令会在一个 monorepository 中安装 Medusa 应用，使用您的项目名称，并设置一个 PostgreSQL 数据库供应用连接。后端（包含管理后台）安装在 monorepository 的 `apps/backend` 目录中。

如果您选择随 Medusa 应用一起安装商店前端，商店前端会安装在 monorepository 的 `apps/storefront` 目录下。

### 安装成功结果

安装成功完成后，Medusa 应用将在 `http://localhost:9000` 运行。

Medusa 管理后台也在 `http://localhost:9000/app` 运行。安装过程会在您的默认浏览器中打开 Medusa 管理后台以创建用户。您稍后可以使用该用户登录。

如果您还安装了 Next.js Starter Storefront，它将在 `http://localhost:8000` 运行。

您可以通过退出安装命令来停止 Medusa 应用和 Next.js Starter Storefront 的服务器。要再次运行 Medusa 应用的服务器，请参考 [本节](#run-medusa-application-in-development)。

### 安装错误排除

如果在安装过程中遇到错误，请参考以下故障排除指南以获得帮助：

1. [create-medusa-app 故障排除指南](!resources!/troubleshooting/create-medusa-app-errors)。
2. [CORS 错误](!resources!/troubleshooting/cors-errors)。
3. [pnpm 错误](!resources!/troubleshooting/pnpm)。
4. [所有故障排除指南](!resources!/troubleshooting)。

如果您在任何地方都找不到报告的错误，请打开 [GitHub issue](https://github.com/medusajs/medusa/issues/new/choose)。

---

## 在开发模式下运行 Medusa 应用

要在开发模式下运行 Medusa 应用，请切换到 `backend` 应用的目录并运行以下命令：

```bash
npm run dev
```

这会在 `http://localhost:9000` 运行您的 Medusa 服务器，并在 `http://localhost:9000/app` 运行 Medusa 管理后台。

> **提示**
> 
> 有关启动和配置 Next.js Starter Storefront 的详细信息，请参考 [Next.js Starter Storefront 文档](!resources!/nextjs-starter)。

如果您对 `src` 目录下的代码进行任何更改，应用将重新启动（管理后台自定义除外，它是热重载的），为您提供无缝的开发体验，无需刷新浏览器即可查看更改。

---

## 创建 Medusa 管理用户

除了在管理后台创建管理员用户外，您还可以使用 Medusa 的 CLI 工具创建用户。

在 Medusa 应用的目录（`apps/backend`）中运行以下命令来创建新的管理员用户：

```bash
npx medusa user -e admin@medusajs.com -p supersecret
```

将 `admin@medusajs.com` 和 `supersecret` 分别替换为用户的电子邮件和密码。

然后您可以使用用户的凭据登录到 Medusa 管理应用。

---

## 项目文件

您的 Medusa 应用项目（`apps/backend`）将具有以下文件和目录：

### src

此目录是您自定义开发的中心位置。它包括以下子目录：

- `admin`：存放您管理后台的自定义 [widgets](../fundamentals/admin/widgets.md) 和 [UI routes](../fundamentals/admin/ui-routes.md)。
- `api`：存放您的自定义 [API routes](../fundamentals/api-routes.md)，这些路由作为端点添加到您的 Medusa 应用中。
- `jobs`：存放您的 [scheduled jobs](../fundamentals/scheduled-jobs.md)，这些作业在 Medusa 应用运行时按指定的时间间隔运行。
- `links`：存放您的 [module links](../fundamentals/module-links.md)，这些链接在不同模块的数据模型之间建立关联。
- `modules`：存放您的自定义 [modules](../fundamentals/modules.md)，这些模块实现自定义业务逻辑。
- `scripts`：存放您的自定义 [scripts](../fundamentals/custom-cli-scripts.md)，这些脚本使用 Medusa 的 CLI 工具执行。
- `subscribers`：存放您的 [event listeners](../fundamentals/events-and-subscribers.md)，这些监听器在发出事件时异步执行。
- `workflows`：存放您的自定义 [flows](../fundamentals/workflows.md)，这些流程可以从应用中的任何位置执行。

### medusa-config.ts

此文件包含您的 [Medusa configurations](../configurations/medusa-config.md)，例如您的 PostgreSQL 数据库配置。

### .medusa

`.medusa` 目录包含运行 `build` 命令时由 Medusa 生成的类型和其他文件。不要修改任何文件或将它们提交到您的仓库。

有关生成类型的更多信息，请参阅 [自动生成类型](../fundamentals/generated-types.md)。

---

## 配置 Medusa 应用

默认情况下，您的 Medusa 应用配备了基本配置以开始开发。

如果您在配置方面遇到问题（例如 CORS 配置），或者需要更改默认配置，请参考 [Medusa 配置](../configurations/medusa-config.md) 指南。

---

## 更新 Medusa 应用

请参考 [更新 Medusa](../update.md) 指南了解如何更新您的 Medusa 项目。

---

## 下一步

在下一章中，您将学习 Medusa 应用的架构，然后学习如何自定义您的应用以构建自定义功能。
