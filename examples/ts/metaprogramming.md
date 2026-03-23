# Runtime Decoration and Metaprogramming Examples

## Decorators hide behavior

**Bad:**
```ts
class PaymentService {
  @Retry(3)
  @CircuitBreaker({ threshold: 5 })
  @Log('info')
  @Transactional()
  async charge(user: User, amount: number): Promise<Receipt> {
    return this.gateway.charge(user.paymentMethod, amount);
  }
}
```

**Good:**
```ts
/** Charges the user's payment method. Retries up to 3 times on transient failure. */
async function chargeWithRetry(
  gateway: PaymentGateway,
  db: Database,
  user: User,
  amount: number,
): Promise<Receipt> {
  return withTransaction(db, () =>
    retry(3, () => gateway.charge(user.paymentMethod, amount))
  );
}
```

## Prototype mutation and monkey-patching

**Bad:**
```ts
// Extending a built-in prototype
(Array.prototype as any).sum = function () {
  return this.reduce((a: number, b: number) => a + b, 0);
};

// Patching a third-party class
const original = SomeLibrary.prototype.fetch;
SomeLibrary.prototype.fetch = function (...args) {
  console.log('intercepted');
  return original.apply(this, args);
};
```

**Good:**
```ts
/** Returns the sum of a numeric array. */
const sum = (nums: readonly number[]): number =>
  nums.reduce((a, b) => a + b, 0);
```

## `Proxy` and `Reflect`

**Bad:**
```ts
// A proxy that auto-saves on every property write
const user = new Proxy(rawUser, {
  set(target, key, value) {
    target[key as keyof User] = value;
    db.save(target); // invisible side effect on every assignment
    return true;
  }
});

user.name = 'Alice'; // looks like a simple assignment — it is not
```

**Good:**
```ts
/** Updates a user field and persists the change. */
async function updateUser(
  db: Database,
  user: User,
  patch: Partial<User>,
): Promise<User> {
  const updated = { ...user, ...patch };
  await db.users.save(updated);
  return updated;
}
```
