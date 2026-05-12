# 支付模块

在本节文档中，您将找到学习支付模块以及如何在应用中使用它的资源。

Medusa 通过支付模块提供开箱即用的支付相关功能。支付模块是一个独立的包，提供支付领域的功能。

## 支付功能

- **支付处理**：处理各种支付方式
- **支付集成**：支持多种支付网关
- **退款处理**：处理订单退款
- **支付状态管理**：跟踪支付状态
- **多币种支持**：支持多种货币支付

---

## 支付流程

### 1. 创建支付会话

```ts
import { Modules } from "@medusajs/framework/utils"

const paymentService = container.resolve(Modules.PAYMENT)

const session = await paymentService.createPaymentSession({
  cart_id: "cart_123",
  provider_id: "stripe",
})
```

### 2. 授权支付

```ts
const result = await paymentService.authorizePayment(session.id, {
  payment_method: {
    type: "card",
    card: {
      number: "4242424242424242",
      exp_month: 12,
      exp_year: 2025,
      cvc: "123",
    },
  },
})
```

### 3. 捕获支付

```ts
const capture = await paymentService.capturePayment(session.id)
```

### 4. 退款

```ts
const refund = await paymentService.createRefund({
  payment_id: "pay_123",
  amount: 1000,
})
```

---

## 支付状态

| 状态 | 描述 |
|------|------|
| `pending` | 等待支付授权 |
| `authorized` | 已授权，等待捕获 |
| `captured` | 已捕获，支付完成 |
| `refunded` | 已退款 |
| `failed` | 支付失败 |
| `canceled` | 支付取消 |

---

## 支付提供商

Medusa 支持多种支付提供商：

| 提供商 | 描述 |
|--------|------|
| **Stripe** | 信用卡支付 |
| **PayPal** | PayPal 支付 |
| **Klarna** | 先买后付 |
| **Adyen** | 多渠道支付 |
| **Braintree** | 支付网关 |

---

## 自定义支付提供商

您可以创建自定义支付提供商：

```ts
import { AbstractPaymentProvider } from "@medusajs/framework"

class CustomPaymentProvider extends AbstractPaymentProvider {
  async authorizePayment(session, context) {
    // 授权逻辑
    return { status: "authorized" }
  }

  async capturePayment(session, context) {
    // 捕获逻辑
    return { status: "captured" }
  }

  async refundPayment(session, context) {
    // 退款逻辑
    return { status: "refunded" }
  }
}
```
