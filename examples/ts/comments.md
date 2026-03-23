# Comments Examples

## Docstrings are mandatory on public API

**Bad:**
```ts
export function charge(user: User, subscription: Subscription): Transaction {
  // ...
}
```

**Good:**
```ts
/**
 * Initiates a charge for the given user's subscription.
 * Returns a transaction record regardless of success or failure.
 * Throws `PaymentError` if the payment gateway is unreachable.
 */
export function charge(user: User, subscription: Subscription): Transaction {
  // ...
}
```

## Comments declare, they do not apologize

**Bad:**
```ts
// Check if subscription is active.
if (subscription.endDate > Date.now) {  }
```

```ts
// Loop through users and accumulate totals
// We do it this way because the API doesn't support batching
let total = 0;
for (const u of users) {
  total += await fetchBalance(u); // has to be sequential, not parallel
}
```

**Good:**
```ts
const isSubscriptionActive = subscription.endDate > Date.now;
if (isSubscriptionActive) { /* ... */ }
```

```ts
/** Sequential fetch required: payment API enforces per-user rate limits. */
const balances = await fetchBalancesSequentially(users);
const total = sum(balances);
```

## Don't leave commented out code in your codebase

**Bad:**
```ts
type User = {
  name: string;
  email: string;
  // age: number;
  // jobPosition: string;
}
```

**Good:**
```ts
type User = {
  name: string;
  email: string;
}
```

## Don't have journal comments

**Bad:**
```ts
/**
 * 2016-12-20: Removed monads, didn't understand them (RM)
 * 2016-10-01: Improved using special monads (JP)
 * 2016-02-03: Added type-checking (LI)
 * 2015-03-14: Implemented combine (JR)
 */
function combine(a: number, b: number): number {
  return a + b;
}
```

**Good:**
```ts
/** Returns the sum of two numbers. */
function combine(a: number, b: number): number {
  return a + b;
}
```

## Avoid positional markers

**Bad:**
```ts
////////////////////////////////////////////////////////////////////////////////
// Client class
////////////////////////////////////////////////////////////////////////////////
class Client {
  ////////////////////////////////////////////////////////////////////////////////
  // public methods
  ////////////////////////////////////////////////////////////////////////////////
  public describe(): string { /* ... */ }

  ////////////////////////////////////////////////////////////////////////////////
  // private methods
  ////////////////////////////////////////////////////////////////////////////////
  private describeAddress(): string { /* ... */ }
}
```

**Good:**
```ts
/** Represents a customer account. */
class Client {
  public describe(): string { /* ... */ }
  private describeAddress(): string { /* ... */ }
}
```

## TODO comments

**Bad:**
```ts
function getActiveSubscriptions(): Promise<Subscription[]> {
  // ensure `dueDate` is indexed.
  return db.subscriptions.find({ dueDate: { $lte: new Date() } });
}
```

**Good:**
```ts
/** Returns all subscriptions that have not yet reached their due date. */
function getActiveSubscriptions(): Promise<Subscription[]> {
  // TODO: ensure `dueDate` is indexed.
  return db.subscriptions.find({ dueDate: { $lte: new Date() } });
}
```
