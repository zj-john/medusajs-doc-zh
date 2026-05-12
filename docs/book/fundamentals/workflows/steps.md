# 工作流步骤

在本章中，您将学习如何创建和使用工作流步骤。

## 步骤概述

步骤是工作流的基本组成单元。每个步骤执行一个特定的任务，可以接收输入并返回输出。

## 创建步骤

### 基本步骤

```ts
import { Step } from "@medusajs/framework/workflows"

const myStep = Step(
  "my-step",
  async (input, context) => {
    // 步骤逻辑
    return { result: "success" }
  }
)
```

### 步骤参数

| 参数 | 类型 | 描述 |
|------|------|------|
| `name` | `string` | 步骤名称，用于标识和日志 |
| `handler` | `function` | 步骤执行函数 |
| `options` | `object` | 步骤配置选项 |

### 步骤配置选项

```ts
const myStep = Step(
  "my-step",
  async (input) => { /* ... */ },
  {
    retries: 3,           // 重试次数，默认 0
    retryDelay: 1000,     // 重试间隔（毫秒），默认 1000
    timeout: 60000,       // 超时时间（毫秒），默认 60000
    skipOnError: false,   // 错误时是否跳过，默认 false
    logging: true         // 是否记录日志，默认 true
  }
)
```

---

## 步骤输入和输出

### 输入参数

```ts
interface CreateProductInput {
  name: string
  price: number
}

const createProduct = Step(
  "create-product",
  async (input: CreateProductInput) => {
    return {
      id: "prod-123",
      name: input.name,
      price: input.price
    }
  }
)
```

### 输出传递

```ts
const validateInput = Step("validate", async (input) => {
  return { valid: true, data: input }
})

const processData = Step("process", async (input: { data }) => {
  return { processed: input.data }
})

export const workflow = createWorkflow(
  "my-workflow",
  (input) => {
    const validation = validateInput(input)
    const result = processData({ data: validation.data })
    return result
  }
)
```

---

## 步骤上下文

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
  async (input, { workflowId, stepId, executionId }) => {
    console.log(`Workflow: ${workflowId}`)
    console.log(`Step: ${stepId}`)
    console.log(`Execution: ${executionId}`)
    return {}
  }
)
```

---

## 错误处理

### 重试机制

```ts
const flakyStep = Step(
  "flaky-step",
  async (input) => {
    if (Math.random() > 0.7) {
      throw new Error("Temporary failure")
    }
    return { success: true }
  },
  {
    retries: 3,
    retryDelay: 2000
  }
)
```

### 自定义错误处理

```ts
const handleError = Step(
  "handle-error",
  async (input: { error: Error }) => {
    console.error("Error occurred:", input.error.message)
    // 执行恢复逻辑
    return { recovered: true }
  }
)

export const workflow = createWorkflow(
  "with-recovery",
  (input) => {
    try {
      return riskyStep(input)
    } catch (error) {
      return handleError({ error })
    }
  }
)
```

---

## 并行步骤

### 基本用法

```ts
import { ParallelStep } from "@medusajs/framework/workflows"

const step1 = Step("step1", async () => ({ result: "step1" }))
const step2 = Step("step2", async () => ({ result: "step2" }))
const step3 = Step("step3", async () => ({ result: "step3" }))

export const parallelWorkflow = createWorkflow(
  "parallel",
  (input) => {
    const [result1, result2, result3] = ParallelStep([
      step1(input),
      step2(input),
      step3(input)
    ])
    
    return {
      combined: [result1.result, result2.result, result3.result]
    }
  }
)
```

### 并行步骤配置

```ts
const results = ParallelStep(
  [step1(input), step2(input)],
  {
    timeout: 30000,           // 总超时时间
    continueOnError: false     // 某个步骤失败时是否继续
  }
)
```

---

## 条件步骤

### 基本用法

```ts
import { ConditionalStep } from "@medusajs/framework/workflows"

const processDigital = Step("digital", async () => ({ type: "digital" }))
const processPhysical = Step("physical", async () => ({ type: "physical" }))

export const conditionalWorkflow = createWorkflow(
  "conditional",
  (input) => {
    const result = ConditionalStep(
      input.isDigital,
      processDigital(input),
      processPhysical(input)
    )
    return result
  }
)
```

### 多条件分支

```ts
const result = ConditionalStep(
  input.type === "digital",
  processDigital(input),
  ConditionalStep(
    input.type === "physical",
    processPhysical(input),
    processOther(input)
  )
)
```

---

## 步骤组合

### 顺序执行

```ts
export const sequentialWorkflow = createWorkflow(
  "sequential",
  (input) => {
    const step1Result = step1(input)
    const step2Result = step2({ prev: step1Result })
    const step3Result = step3({ prev: step2Result })
    return step3Result
  }
)
```

### 嵌套工作流

```ts
import { childWorkflow } from "./child-workflow"

export const parentWorkflow = createWorkflow(
  "parent",
  (input) => {
    const childResult = childWorkflow.run({
      input: { data: input },
      context: { container: input.container }
    })
    return { childResult }
  }
)
```

---

## 示例：订单退款步骤

```ts
import { Step } from "@medusajs/framework/workflows"

const validateRefund = Step(
  "validate-refund",
  async (input: { orderId: string }, { container }) => {
    const orderService = container.resolve("orderService")
    const order = await orderService.retrieve(input.orderId)
    
    if (order.status !== "completed") {
      throw new Error("Order is not completed")
    }
    
    if (order.refunded_total === order.total) {
      throw new Error("Order already fully refunded")
    }
    
    return { order }
  }
)

const processRefund = Step(
  "process-refund",
  async (input: { order }, { container }) => {
    const paymentService = container.resolve("paymentService")
    const refundAmount = input.order.total - input.order.refunded_total
    
    const refund = await paymentService.refund(
      input.order.payment_id,
      refundAmount
    )
    
    return { refund }
  },
  {
    retries: 2,
    retryDelay: 5000
  }
)

const updateOrder = Step(
  "update-order",
  async (input: { order, refund }, { container }) => {
    const orderService = container.resolve("orderService")
    
    await orderService.update(input.order.id, {
      refunded_total: input.order.total
    })
    
    return { updated: true }
  }
)

const sendRefundNotification = Step(
  "send-notification",
  async (input: { order, refund }) => {
    // 发送退款通知
    return { notificationSent: true }
  }
)

export const refundWorkflow = createWorkflow(
  "refund",
  (input) => {
    const validation = validateRefund({ orderId: input.orderId })
    const refund = processRefund({ order: validation.order })
    const update = updateOrder({ 
      order: validation.order, 
      refund: refund.refund 
    })
    sendRefundNotification({ 
      order: validation.order, 
      refund: refund.refund 
    })
    
    return { 
      success: update.updated,
      refundId: refund.refund.id 
    }
  }
)
```

---

## 最佳实践

### 步骤设计
- 每个步骤只做一件事
- 保持步骤独立
- 使用描述性的步骤名称

### 错误处理
- 为可能失败的步骤设置重试
- 添加错误恢复步骤
- 记录详细的错误信息

### 性能优化
- 使用并行步骤提高吞吐量
- 设置合理的超时时间
- 避免在步骤中进行阻塞操作

---

## 下一步

了解如何创建自定义模块来扩展 Medusa 的功能。
