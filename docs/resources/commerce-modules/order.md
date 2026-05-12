# 订单模块

在本节文档中，您将找到学习订单模块以及如何在应用中使用它的资源。

> **寻找无代码文档？**
> 
> 请参考 [Medusa 管理后台用户指南](!user-guide!/orders) 了解如何使用仪表板管理订单。

Medusa 通过订单模块提供开箱即用的订单相关功能。[模块](!docs!/learn/fundamentals/modules) 是一个独立的包，提供单个领域的功能。Medusa 的每个商业功能都放在商业模块中，例如这个订单模块。

> **注意**
> 
> 在 [本文档](!docs!/learn/fundamentals/modules/isolation) 中了解更多关于模块隔离的原因。

## 订单功能

- [订单管理](./concepts)：存储和管理订单以检索、创建、取消和执行其他操作。
- [草稿订单](./draft-orders)：允许商家代表客户创建订单作为草稿订单，稍后转换为常规订单。
- [应用促销调整](./promotion-adjustments)：通过添加调整行来应用促销或折扣到订单的商品和配送方式，这些调整行会计入其小计。
- [应用税务行](./tax-lines)：将税务行应用于订单的商品和配送方式。
- [退货](./return)、[编辑](./edit)、[换货](./exchange) 和 [索赔](./claim)：通过 [版本控制](./order-versioning) 对订单进行更改，包括编辑、退货或换货其商品。

---

## 如何使用订单模块

在您的 Medusa 应用中，围绕商业模块构建流程。流程构建为 [工作流](!docs!/learn/fundamentals/workflows)，这是一种特殊功能，由一系列步骤组成，保证数据一致性和可靠的回滚机制。

您可以构建自定义工作流和步骤。您也可以重用 Medusa 的工作流和步骤，这些由 `@medusajs/medusa/core-flows` 包提供。

### 示例：创建草稿订单工作流

```ts title="src/workflows/create-draft-order.ts"
import { 
  createWorkflow, 
  WorkflowResponse,
  createStep,
  StepResponse,
} from "@medusajs/framework/workflows-sdk"
import { Modules } from "@medusajs/framework/utils"

const createDraftOrderStep = createStep(
  "create-order",
  async ({}, { container }) => {
    const orderModuleService = container.resolve(Modules.ORDER)

    const draftOrder = await orderModuleService.createOrders({
      currency_code: "usd",
      items: [
        {
          title: "Shirt",
          quantity: 1,
          unit_price: 3000,
        },
      ],
      shipping_methods: [
        {
          name: "Express shipping",
          amount: 3000,
        },
      ],
      status: "draft",
    })

    return new StepResponse({ draftOrder }, draftOrder.id)
  },
  async (draftOrderId, { container }) => {
    if (!draftOrderId) {
      return
    }
    const orderModuleService = container.resolve(Modules.ORDER)

    await orderModuleService.deleteOrders([draftOrderId])
  }
)

export const createDraftOrderWorkflow = createWorkflow(
  "create-draft-order",
  () => {
    const { draftOrder } = createDraftOrderStep()

    return new WorkflowResponse({
      draftOrder,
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
import { createDraftOrderWorkflow } from "../../workflows/create-draft-order"

export async function GET(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { result } = await createDraftOrderWorkflow(req.scope)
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
import { createDraftOrderWorkflow } from "../workflows/create-draft-order"

export default async function handleUserCreated({
  event: { data },
  container,
}: SubscriberArgs<{ id: string }>) {
  const { result } = await createDraftOrderWorkflow(container)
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
import { createDraftOrderWorkflow } from "../workflows/create-draft-order"

export default async function myCustomJob(
  container: MedusaContainer
) {
  const { result } = await createDraftOrderWorkflow(container)
    .run()

  console.log(result)
}

export const config = {
  name: "run-once-a-day",
  schedule: `0 0 * * *`,
}
```

在 [本文档](!docs!/learn/fundamentals/workflows) 中了解更多关于工作流的信息。
