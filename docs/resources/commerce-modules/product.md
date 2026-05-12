# 产品模块

在本节文档中，您将找到学习产品模块以及如何在应用中使用它的资源。

> **寻找无代码文档？**
> 
> 请参考 [Medusa 管理后台用户指南](!user-guide!/products) 了解如何使用仪表板管理产品。

Medusa 通过产品模块提供开箱即用的产品相关功能。[模块](!docs!/learn/fundamentals/modules) 是一个独立的包，提供单个领域的功能。Medusa 的每个商业功能都放在商业模块中，例如这个产品模块。

> **注意**
> 
> 在 [本文档](!docs!/learn/fundamentals/modules/isolation) 中了解更多关于模块隔离的原因。

## 产品功能

- [产品管理](/references/product/models/Product)：存储和管理产品。产品有自定义选项（如颜色或尺寸），产品中的每个变体设置这些选项的值。
- [产品组织](/references/product/models)：产品模块提供用于组织产品的不同数据模型，包括类别、集合、标签等。
- [套装和多部件产品](../inventory/inventory-kit)：为单个产品创建和管理库存套件，允许您实现套装或多部件产品等用例。
- [分层定价和价格规则](../pricing/price-rules)：使用分层和规则为产品变体设置价格，允许您创建复杂的定价策略。

---

## 如何使用产品模块

在您的 Medusa 应用中，围绕商业模块构建流程。流程构建为 [工作流](!docs!/learn/fundamentals/workflows)，这是一种特殊功能，由一系列步骤组成，保证数据一致性和可靠的回滚机制。

您可以构建自定义工作流和步骤。您也可以重用 Medusa 的工作流和步骤，这些由 `@medusajs/medusa/core-flows` 包提供。

### 示例：创建产品工作流

```ts title="src/workflows/create-product.ts"
import { 
  createWorkflow, 
  WorkflowResponse,
  createStep,
  StepResponse,
} from "@medusajs/framework/workflows-sdk"
import { Modules } from "@medusajs/framework/utils"

const createProductStep = createStep(
  "create-product",
  async ({}, { container }) => {
    const productService = container.resolve(Modules.PRODUCT)

    const product = await productService.createProducts({
      title: "Medusa Shirt",
      options: [
        {
          title: "Color",
          values: ["Black", "White"],
        },
      ],
      variants: [
        {
          title: "Black Shirt",
          options: {
            Color: "Black",
          },
        },
      ],
    })

    return new StepResponse({ product }, product.id)
  },
  async (productId, { container }) => {
    if (!productId) {
      return
    }
    const productService = container.resolve(Modules.PRODUCT)

    await productService.deleteProducts([productId])
  }
)

export const createProductWorkflow = createWorkflow(
  "create-product",
  () => {
    const { product } = createProductStep()

    return new WorkflowResponse({
      product,
    })
  }
)
```

### 在 API 路由中执行工作流

```ts title="src/api/workflow/route.ts"
import type {
  MedusaRequest,
  MedusaResponse,
} from "@medusajs/framework/http"
import { createProductWorkflow } from "../../workflows/create-product"

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { result } = await createProductWorkflow(req.scope)
    .run()

  res.send(result)
}
```

### 在订阅者中执行工作流

```ts title="src/subscribers/user-created.ts"
import {
  type SubscriberConfig,
  type SubscriberArgs,
} from "@medusajs/framework"
import { createProductWorkflow } from "../workflows/create-product"

export default async function handleUserCreated({
  event: { data },
  container,
}: SubscriberArgs<{ id: string }>) {
  const { result } = await createProductWorkflow(container)
    .run()

  console.log(result)
}

export const config: SubscriberConfig = {
  event: "user.created",
}
```

### 在定时任务中执行工作流

```ts title="src/jobs/run-daily.ts"
import { MedusaContainer } from "@medusajs/framework/types"
import { createProductWorkflow } from "../workflows/create-product"

export default async function myCustomJob(
  container: MedusaContainer
) {
  const { result } = await createProductWorkflow(container)
    .run()

  console.log(result)
}

export const config = {
  name: "run-once-a-day",
  schedule: `0 0 * * *`,
}
```

在 [本文档](!docs!/learn/fundamentals/workflows) 中了解更多关于工作流的信息。
