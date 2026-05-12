# 支付问题故障排除

在本节文档中，您将找到支付相关问题的解决方案。

## 常见支付问题

### 支付会话创建失败

**问题**：无法创建支付会话。

**可能原因**：
- 支付提供商配置错误
- 购物车数据无效
- 网络连接问题

**解决方案**：
```typescript
// 检查支付提供商配置
const paymentService = container.resolve(Modules.PAYMENT)
const providers = await paymentService.listPaymentProviders()
console.log(providers)

// 验证购物车数据
const cart = await cartService.retrieve(cartId)
console.log(cart)

// 检查环境变量
console.log(process.env.STRIPE_API_KEY)
```

### 支付授权失败

**问题**：支付授权失败。

**可能原因**：
- 支付方式无效
- 资金不足
- 支付提供商拒绝

**解决方案**：
```typescript
try {
  const result = await paymentService.authorizePayment(sessionId, {
    payment_method: { /* ... */ }
  })
  
  if (result.status === "failed") {
    console.error(result.error)
  }
} catch (error) {
  console.error("Payment authorization failed:", error)
}
```

### 支付捕获失败

**问题**：无法捕获已授权的支付。

**可能原因**：
- 授权已过期
- 支付金额超过授权金额
- 支付提供商错误

**解决方案**：
```typescript
// 检查授权状态
const session = await paymentService.retrieveSession(sessionId)
console.log(session.status)

// 验证金额
if (captureAmount > session.authorized_amount) {
  throw new Error("Capture amount exceeds authorized amount")
}
```

---

## Stripe 支付问题

### Webhook 签名验证失败

**问题**：Stripe webhook 签名验证失败。

**解决方案**：
```typescript
// 验证 webhook 配置
const stripe = require("stripe")(process.env.STRIPE_API_KEY)

const endpointSecret = process.env.STRIPE_WEBHOOK_SECRET

const sig = request.headers["stripe-signature"]

try {
  const event = stripe.webhooks.constructEvent(
    request.body,
    sig,
    endpointSecret
  )
} catch (error) {
  console.error("Webhook signature verification failed:", error)
}
```

### 支付意图状态错误

**问题**：支付意图状态不正确。

**解决方案**：
```typescript
const stripe = require("stripe")(process.env.STRIPE_API_KEY)

const paymentIntent = await stripe.paymentIntents.retrieve(intentId)

switch (paymentIntent.status) {
  case "requires_payment_method":
    // 需要新的支付方式
    break
  case "requires_confirmation":
    // 需要确认
    break
  case "succeeded":
    // 支付成功
    break
  case "canceled":
    // 支付取消
    break
}
```

---

## PayPal 支付问题

### OAuth 令牌过期

**问题**：PayPal OAuth 令牌过期。

**解决方案**：
```typescript
const paypal = require("@paypal/checkout-server-sdk")

const environment = new paypal.core.SandboxEnvironment(
  process.env.PAYPAL_CLIENT_ID,
  process.env.PAYPAL_CLIENT_SECRET
)

const client = new paypal.core.PayPalHttpClient(environment)

// 自动刷新令牌
const accessToken = await client.fetchAccessToken()
```

### Webhook 事件丢失

**问题**：PayPal webhook 事件未触发。

**解决方案**：
```bash
# 检查 webhook 配置
curl -v -X GET "https://api-m.sandbox.paypal.com/v1/notifications/webhooks" \
  -H "Authorization: Bearer <access_token>"

# 验证 webhook URL
curl -v -X POST "https://your-domain.com/webhooks/paypal" \
  -H "Content-Type: application/json" \
  -d '{"test": true}'
```

---

## 支付日志

### 启用支付日志

```typescript
// medusa-config.ts
export default defineConfig({
  logger: {
    level: "debug",
    transports: [
      {
        type: "file",
        filename: "logs/payment.log",
        level: "debug",
      },
    ],
  },
})
```

### 查看支付日志

```bash
# 查看最近的支付日志
tail -f logs/payment.log

# 搜索错误
grep -i "error" logs/payment.log

# 搜索特定订单
grep "order_123" logs/payment.log
```

---

## 测试支付

### 使用测试卡号

| 卡号 | 描述 |
|------|------|
| `4242 4242 4242 4242` | Stripe 测试卡号 |
| `4000 0000 0000 0002` | 被拒绝的卡号 |
| `4000 0000 0000 0069` | 需要 3D Secure |

### 测试 PayPal

```bash
# 使用 PayPal 沙盒账户
# 邮箱: sb-xxx@personal.example.com
# 密码: xxx
```

---

## 最佳实践

1. **使用沙盒环境**：在生产前使用测试环境
2. **记录日志**：记录所有支付操作
3. **处理异常**：妥善处理支付失败情况
4. **验证配置**：定期验证支付配置
