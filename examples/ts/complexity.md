# Complexity Examples

## Cyclomatic complexity

**Bad:**
```ts
function processOrder(order: Order): Result {
  if (order.type === 'digital') {
    if (order.user.isPremium) {
      if (order.items.length > 10) {
        // ...
      } else if (order.items.length > 5) {
        // ...
      } else {
        // ...
      }
    } else if (order.user.isVerified) {
      // ...
    } else {
      // ...
    }
  } else if (order.type === 'physical') {
    // ...
  }
}
```

**Good:**
```ts
/** Routes a digital order based on user tier and item count. */
function processDigitalOrder(order: Order): Result {
  const handler = selectDigitalHandler(order.user, order.items.length);
  return handler(order);
}

/** Selects the appropriate handler for a digital order. */
function selectDigitalHandler(user: User, itemCount: number): OrderHandler {
  if (user.isPremium) return selectPremiumHandler(itemCount);
  if (user.isVerified) return handleVerifiedUser;
  return handleDefaultUser;
}
```
