# 工作流概述

在本章中，您将学习如何创建和使用工作流来实现复杂的业务逻辑。

## 工作流系统概述

Medusa 的工作流系统允许您将复杂的业务逻辑分解为可重用的步骤。工作流可以从 API 路由、事件订阅者或其他工作流中触发。

## 创建工作流

### 步骤 1：创建工作流文件

在 `src/workflows` 目录中创建一个新的工作流文件：

```ts
// src/workflows/order-fulfillment.ts
import { createWorkflow, Step, WorkflowData } from "@medusajs/framework/workflows"

interface OrderFulfillmentInput {
  orderId: string
  fulfillmentProviderId: string
}

const fulfillOrder = Step(
  "fulfill-order",
  async (input: { orderId: string; providerId: string }) => {
    const fulfillmentService = input.container.resolve("fulfillmentService")
    
    await fulfillmentService.createFulfillment(
      input.orderId,
      input.providerId
    )
    
    return { success: true }
  }
)

export const orderFulfillmentWorkflow = createWorkflow(
  "order-fulfillment",
  (input: WorkflowData<OrderFulfillmentInput>) => {
    return fulfillOrder({
      orderId: input.orderId,
      providerId: input.fulfillmentProviderId
    })
  }
)
```

### 步骤 2：定义工作流步骤

工作流由多个步骤组成：

```ts
const validateOrder = Step(
  "validate-order",
  async (input) => {
    // 验证订单状态
    return { valid: true }
  }
)

const createShipment = Step(
  "create-shipment",
  async (input) => {
    // 创建发货
    return { shipmentId: "ship-123" }
  }
)

const sendNotification = Step(
  "send-notification",
  async (input) => {
    // 发送通知
    return { sent: true }
  }
)

export const fulfillmentWorkflow = createWorkflow(
  "fulfillment",
  (input) => {
    const validation = validateOrder(input)
    const shipment = createShipment({
      orderId: input.orderId,
      validated: validation.valid
    })
    sendNotification({
      orderId: input.orderId,
      shipmentId: shipment.shipmentId
    })
    
    return { shipmentId: shipment.shipmentId }
  }
)
```

---

## 工作流步骤

### 步骤类型

| 类型 | 描述 |
|------|------|
| `Step` | 基本步骤，执行单个任务 |
| `ParallelStep` | 并行执行多个步骤 |
| `ConditionalStep` | 根据条件执行不同步骤 |

### 步骤配置

```ts
const myStep = Step(
  "my-step",
  async (input) => {
    // 步骤逻辑
  },
  {
    retries: 3,           // 重试次数
    timeout: 60000,       // 超时时间（毫秒）
    skipOnError: false    // 错误时是否跳过
  }
)
```

---

## 执行工作流

### 从 API 路由执行

```ts
import { MedusaRequest, MedusaResponse } from "@medusajs/framework"
import { orderFulfillmentWorkflow } from "../workflows/order-fulfillment"

export async function POST(
  req: MedusaRequest,
  res: MedusaResponse
) {
  const { orderId, fulfillmentProviderId } = req.body
  
  const result = await orderFulfillmentWorkflow.run({
    input: { orderId, fulfillmentProviderId },
    context: { container: req.scope }
  })
  
  res.json(result)
}
```

### 从事件订阅者执行

```ts
import { 
  OrderService, 
  type SubscriberConfig, 
  type SubscriberArgs 
} from "@medusajs/framework"
import { orderFulfillmentWorkflow } from "../workflows/order-fulfillment"

export default async function orderPlacedHandler({
  data, eventName, container
}: SubscriberArgs<OrderService.Events.PLACED>) {
  await orderFulfillmentWorkflow.run({
    input: { 
      orderId: data.id, 
      fulfillmentProviderId: "default" 
    },
    context: { container }
  })
}

export const config: SubscriberConfig = {
  event: OrderService.Events.PLACED
}
```

---

## 工作流上下文

### 访问容器

```ts
const myStep = Step(
  "my-step",
  async (input, { container }) => {
    const productService = container.resolve("productService")
    const products = await productService.list()
    
    return { products }
  }
)
```

### 访问工作流信息

```ts
const myStep = Step(
  "my-step",
  async (input, { workflowId, stepId }) => {
    console.log(`Workflow: ${workflowId}, Step: ${stepId}`)
    return {}
  }
)
```

---

## 错误处理

### 重试机制

```ts
const retryStep = Step(
  "retry-step",
  async (input) => {
    // 可能失败的操作
    if (Math.random() > 0.5) {
      throw new Error("Random failure")
    }
    return { success: true }
  },
  {
    retries: 3,
    retryDelay: 1000  // 重试间隔（毫秒）
  }
)
```

### 错误处理步骤

```ts
const handleError = Step(
  "handle-error",
  async (input) => {
    console.log("Error occurred:", input.error)
    // 执行错误处理逻辑
    return { handled: true }
  }
)

export const workflowWithErrorHandling = createWorkflow(
  "with-error-handling",
  (input) => {
    try {
      const result = riskyStep(input)
      return result
    } catch (error) {
      return handleError({ error })
    }
  }
)
```

---

## 并行执行

```ts
import { ParallelStep } from "@medusajs/framework/workflows"

const processPayment = Step("process-payment", async (input) => {
  return { paymentId: "pay-123" }
})

const reserveInventory = Step("reserve-inventory", async (input) => {
  return { reserved: true }
})

export const orderProcessingWorkflow = createWorkflow(
  "order-processing",
  (input) => {
    const [paymentResult, inventoryResult] = ParallelStep([
      processPayment(input),
      reserveInventory(input)
    ])
    
    return {
      paymentId: paymentResult.paymentId,
      reserved: inventoryResult.reserved
    }
  }
)
```

---

## 条件分支

```ts
import { ConditionalStep } from "@medusajs/framework/workflows"

const processDigitalOrder = Step("process-digital", async (input) => {
  return { type: "digital" }
})

const processPhysicalOrder = Step("process-physical", async (input) => {
  return { type: "physical" }
})

export const orderWorkflow = createWorkflow(
  "order-workflow",
  (input) => {
    const result = ConditionalStep(
      input.isDigital,
      processDigitalOrder(input),
      processPhysicalOrder(input)
    )
    
    return result
  }
)
```

---

## 示例：订单处理工作流

```ts
import { 
  createWorkflow, 
  Step, 
  ParallelStep, 
  ConditionalStep,
  WorkflowData 
} from "@medusajs/framework/workflows"

interface OrderProcessingInput {
  orderId: string
}

const validateOrder = Step(
  "validate-order",
  async (input: { orderId: string }, { container }) => {
    const orderService = container.resolve("orderService")
    const order = await orderService.retrieve(input.orderId)
    
    if (order.status !== "pending") {
      throw new Error("Order is not pending")
    }
    
    return { order }
  }
)

const processPayment = Step(
  "process-payment",
  async (input: { order }) => {
    // 处理支付逻辑
    return { paymentProcessed: true }
  }
)

const reserveInventory = Step(
  "reserve-inventory",
  async (input: { order }) => {
    // 预留库存逻辑
    return { reserved: true }
  }
)

const sendConfirmation = Step(
  "send-confirmation",
  async (input: { order }) => {
    // 发送确认邮件
    return { emailSent: true }
  }
)

export const orderProcessingWorkflow = createWorkflow(
  "order-processing",
  (input: WorkflowData<OrderProcessingInput>) => {
    const validation = validateOrder({ orderId: input.orderId })
    
    const [paymentResult, inventoryResult] = ParallelStep([
      processPayment({ order: validation.order }),
      reserveInventory({ order: validation.order })
    ])
    
    const confirmation = sendConfirmation({ order: validation.order })
    
    return {
      orderId: input.orderId,
      paymentProcessed: paymentResult.paymentProcessed,
      inventoryReserved: inventoryResult.reserved,
      confirmationSent: confirmation.emailSent
    }
  }
)
```

---

## 最佳实践

### 工作流设计
- 将复杂逻辑分解为小步骤
- 使用描述性的步骤名称
- 保持步骤独立和可重用

### 错误处理
- 使用重试机制处理临时错误
- 添加错误处理步骤
- 记录工作流执行日志

### 性能优化
- 使用并行步骤提高效率
- 设置合理的超时时间
- 避免在工作流中进行长时间操作

---

## 下一步

了解如何创建自定义模块来扩展 Medusa 的功能。
