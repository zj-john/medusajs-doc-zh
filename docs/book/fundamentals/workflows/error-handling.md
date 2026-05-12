# 工作流错误处理

在本章中，您将学习如何处理工作流中的错误和异常。

## 错误处理概述

工作流可能在执行过程中遇到各种错误。Medusa 提供了多种机制来处理这些错误，包括重试、错误恢复和回滚。

## 错误类型

### 业务错误

业务逻辑导致的错误，如无效输入、权限不足等：

```ts
import { MedusaError } from "@medusajs/framework"

throw new MedusaError(
  MedusaError.Types.INVALID_DATA,
  "Invalid product data"
)
```

### 系统错误

基础设施或外部服务导致的错误：

```ts
throw new MedusaError(
  MedusaError.Types.UNEXPECTED_STATE,
  "Database connection failed"
)
```

### 第三方错误

外部 API 调用失败：

```ts
throw new MedusaError(
  MedusaError.Types.FAILURE,
  "Payment gateway unavailable"
)
```

---

## 重试机制

### 基本重试配置

```ts
const flakyStep = Step(
  "flaky-step",
  async (input) => {
    // 可能失败的操作
    if (Math.random() > 0.5) {
      throw new Error("Temporary failure")
    }
    return { success: true }
  },
  {
    retries: 3,           // 最大重试次数
    retryDelay: 1000,     // 重试间隔（毫秒）
    retryDelayMultiplier: 2  // 重试间隔倍增系数
  }
)
```

### 指数退避

```ts
const apiCallStep = Step(
  "api-call",
  async (input) => {
    const response = await fetch("https://api.example.com/data")
    if (!response.ok) {
      throw new Error("API call failed")
    }
    return response.json()
  },
  {
    retries: 5,
    retryDelay: 1000,
    retryDelayMultiplier: 2,  // 1s, 2s, 4s, 8s, 16s
    maxRetryDelay: 30000      // 最大重试间隔
  }
)
```

---

## 错误处理步骤

### 错误恢复

```ts
const processPayment = Step(
  "process-payment",
  async (input) => {
    // 处理支付
    throw new Error("Payment failed")
  }
)

const handlePaymentFailure = Step(
  "handle-failure",
  async (input: { error: Error }) => {
    console.error("Payment failed:", input.error.message)
    // 执行恢复逻辑：发送通知、记录日志等
    return { recovered: true, fallbackMethod: "manual" }
  }
)

export const paymentWorkflow = createWorkflow(
  "payment",
  (input) => {
    try {
      return processPayment(input)
    } catch (error) {
      return handlePaymentFailure({ error })
    }
  }
)
```

### 部分失败处理

```ts
const processItems = Step(
  "process-items",
  async (input: { items }) => {
    const results = []
    const failures = []
    
    for (const item of input.items) {
      try {
        const result = await processItem(item)
        results.push(result)
      } catch (error) {
        failures.push({ item, error: error.message })
      }
    }
    
    return { results, failures }
  }
)
```

---

## 工作流回滚

### 补偿事务

```ts
const createOrder = Step(
  "create-order",
  async (input) => {
    const order = await createOrderRecord(input)
    return { order }
  }
)

const reserveInventory = Step(
  "reserve-inventory",
  async (input: { order }) => {
    try {
      await inventoryService.reserve(input.order.items)
      return { reserved: true }
    } catch (error) {
      // 回滚订单创建
      await deleteOrderRecord(input.order.id)
      throw error
    }
  }
)

export const orderWorkflow = createWorkflow(
  "order",
  (input) => {
    const order = createOrder(input)
    reserveInventory({ order: order.order })
    return order
  }
)
```

### 显式回滚步骤

```ts
const rollbackOrder = Step(
  "rollback-order",
  async (input: { orderId }) => {
    await deleteOrderRecord(input.orderId)
    await releaseInventory(input.orderId)
    return { rolledBack: true }
  }
)

export const safeOrderWorkflow = createWorkflow(
  "safe-order",
  (input) => {
    try {
      const order = createOrder(input)
      const inventory = reserveInventory({ order: order.order })
      
      if (!inventory.reserved) {
        rollbackOrder({ orderId: order.order.id })
        throw new Error("Inventory reservation failed")
      }
      
      return order
    } catch (error) {
      throw error
    }
  }
)
```

---

## 错误日志和监控

### 步骤日志

```ts
const myStep = Step(
  "my-step",
  async (input, { workflowId, stepId }) => {
    console.log(`[${workflowId}] Executing step: ${stepId}`)
    
    try {
      const result = await doWork(input)
      console.log(`[${workflowId}] Step ${stepId} completed successfully`)
      return result
    } catch (error) {
      console.error(`[${workflowId}] Step ${stepId} failed:`, error.message)
      throw error
    }
  }
)
```

### 工作流监控

```ts
import { WorkflowObserver } from "@medusajs/framework/workflows"

const observer: WorkflowObserver = {
  onStart(workflowId, input) {
    console.log(`Workflow ${workflowId} started`)
  },
  
  onStepStart(workflowId, stepId, input) {
    console.log(`Step ${stepId} started`)
  },
  
  onStepComplete(workflowId, stepId, result) {
    console.log(`Step ${stepId} completed`)
  },
  
  onStepError(workflowId, stepId, error) {
    console.error(`Step ${stepId} failed:`, error)
  },
  
  onComplete(workflowId, result) {
    console.log(`Workflow ${workflowId} completed`)
  },
  
  onError(workflowId, error) {
    console.error(`Workflow ${workflowId} failed:`, error)
  }
}

// 注册观察者
WorkflowObserver.register(observer)
```

---

## 错误传播

### 停止传播

```ts
const stepWithIgnorableError = Step(
  "step-with-ignorable-error",
  async (input) => {
    try {
      return await doWork(input)
    } catch (error) {
      console.warn("Step failed but continuing:", error.message)
      return { success: false, error: error.message }
    }
  }
)
```

### 自定义错误类型

```ts
class RetryableError extends Error {
  constructor(message: string) {
    super(message)
    this.name = "RetryableError"
  }
}

const stepWithCustomError = Step(
  "step-with-custom-error",
  async (input) => {
    const result = await externalService.call()
    
    if (result.status === "rate_limited") {
      throw new RetryableError("Rate limited, retry later")
    }
    
    if (result.status === "permanent_failure") {
      throw new Error("Permanent failure, do not retry")
    }
    
    return result
  },
  {
    retries: 3,
    retryDelay: 5000,
    shouldRetry: (error) => error instanceof RetryableError
  }
)
```

---

## 示例：完整的错误处理工作流

```ts
import { 
  createWorkflow, 
  Step, 
  WorkflowData 
} from "@medusajs/framework/workflows"
import { MedusaError } from "@medusajs/framework"

interface CheckoutInput {
  cartId: string
  paymentMethod: string
}

const validateCart = Step(
  "validate-cart",
  async (input: { cartId }, { container }) => {
    const cartService = container.resolve("cartService")
    const cart = await cartService.retrieve(input.cartId)
    
    if (!cart.items.length) {
      throw new MedusaError(
        MedusaError.Types.INVALID_DATA,
        "Cart is empty"
      )
    }
    
    return { cart }
  }
)

const processPayment = Step(
  "process-payment",
  async (input: { cart, paymentMethod }, { container }) => {
    const paymentService = container.resolve("paymentService")
    
    try {
      const payment = await paymentService.create({
        cart_id: input.cart.id,
        method: input.paymentMethod,
        amount: input.cart.total
      })
      
      if (!payment.success) {
        throw new Error("Payment failed")
      }
      
      return { payment }
    } catch (error) {
      throw new MedusaError(
        MedusaError.Types.FAILURE,
        `Payment processing failed: ${error.message}`
      )
    }
  },
  {
    retries: 2,
    retryDelay: 3000,
    retryDelayMultiplier: 2
  }
)

const createOrder = Step(
  "create-order",
  async (input: { cart, payment }, { container }) => {
    const orderService = container.resolve("orderService")
    
    const order = await orderService.create({
      cart_id: input.cart.id,
      payment_id: input.payment.id
    })
    
    return { order }
  }
)

const releaseCart = Step(
  "release-cart",
  async (input: { cartId }, { container }) => {
    const cartService = container.resolve("cartService")
    await cartService.delete(input.cartId)
    return { released: true }
  }
)

const handleFailure = Step(
  "handle-failure",
  async (input: { error: Error; cartId?: string }) => {
    console.error("Checkout failed:", input.error.message)
    
    if (input.cartId) {
      await releaseCart({ cartId: input.cartId })
    }
    
    return {
      success: false,
      message: input.error.message,
      code: input.error.name
    }
  }
)

export const checkoutWorkflow = createWorkflow(
  "checkout",
  (input: WorkflowData<CheckoutInput>) => {
    try {
      const cartValidation = validateCart({ cartId: input.cartId })
      const payment = processPayment({ 
        cart: cartValidation.cart,
        paymentMethod: input.paymentMethod 
      })
      const order = createOrder({ 
        cart: cartValidation.cart, 
        payment: payment.payment 
      })
      releaseCart({ cartId: input.cartId })
      
      return {
        success: true,
        orderId: order.order.id,
        paymentId: payment.payment.id
      }
    } catch (error) {
      return handleFailure({ 
        error, 
        cartId: input.cartId 
      })
    }
  }
)
```

---

## 最佳实践

### 错误分类
- 区分可重试和不可重试错误
- 使用适当的错误类型
- 提供详细的错误消息

### 重试策略
- 对外部 API 调用使用重试
- 使用指数退避策略
- 设置合理的最大重试次数

### 监控和日志
- 记录工作流执行状态
- 监控失败率
- 告警关键错误

---

## 下一步

了解如何创建自定义模块来扩展 Medusa 的功能。
