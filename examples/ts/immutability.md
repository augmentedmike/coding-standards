# Immutability and Idempotence Examples

## Treat mutation as an exceptional act

**Bad:**
```ts
let user = getUser();
user.name = 'Alice';       // mutation at a distance
user.role = 'admin';       // silent, untraceable

const items = getItems();
items.push(newItem);       // array mutated through a reference the caller still holds
```

**Good:**
```ts
const user = getUser();
const updatedUser: Readonly<User> = { ...user, name: 'Alice', role: 'admin' };

const items = getItems();
const updatedItems = [...items, newItem];
```

## Prefer data transformations over stateful mutations

**Bad:**
```ts
function prepareReport(data: ReportData): void {
  data.rows = data.rows.filter(r => r.active);   // mutation 1
  data.rows.forEach(r => { r.total = r.qty * r.price; }); // mutation 2
  data.rows.sort((a, b) => b.total - a.total);   // mutation 3
  data.summary = data.rows[0];                   // mutation 4
}
```

**Good:**
```ts
/** Produces a prepared report from raw data. Does not modify the input. */
function prepareReport(data: ReportData): PreparedReport {
  const activeRows = data.rows.filter(r => r.active);
  const rowsWithTotals = activeRows.map(r => ({ ...r, total: r.qty * r.price }));
  const sortedRows = [...rowsWithTotals].sort((a, b) => b.total - a.total);
  return { rows: sortedRows, summary: sortedRows[0] };
}
```

## Derived state is not stored state

**Bad:**
```ts
type Cart = {
  items: Item[];
  totalPrice: number;   // stored — will drift
  itemCount: number;    // stored — will drift
};
```

**Good:**
```ts
type Cart = {
  items: readonly Item[];
};

const totalPrice = (cart: Cart): number =>
  cart.items.reduce((sum, item) => sum + item.price * item.qty, 0);

const itemCount = (cart: Cart): number => cart.items.length;
```

## Idempotence: operations that can be applied repeatedly without harm

**Bad:**
```ts
// Inserting unconditionally — duplicates on retry
await db.payments.insert({ id: paymentId, amount, status: 'pending' });

// Incrementing — double-counts on retry
await db.accounts.update({ id }, { $inc: { balance: amount } });
```

**Good:**
```ts
// Upsert — safe to retry
await db.payments.upsert(
  { id: paymentId },
  { id: paymentId, amount, status: 'pending' },
);

// Conditional update — idempotent
await db.accounts.update(
  { id, processedPayments: { $not: { $elemMatch: { id: paymentId } } } },
  { $inc: { balance: amount }, $push: { processedPayments: { id: paymentId } } },
);
```
