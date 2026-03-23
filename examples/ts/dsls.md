# DSLs and Domain Language Examples

## Domain language: name the things that exist in the domain

**Bad:**
```ts
function proc(e: Entity, t: string, v: number): Result {
  if (t === 'cr') return applyDelta(e, v);
  if (t === 'dr') return applyDelta(e, -v);
  throw new Error('unknown');
}
```

**Good:**
```ts
/** Credits the given amount to an account. */
function credit(account: Account, amount: Money): Account {
  return { ...account, balance: account.balance + amount };
}

/** Debits the given amount from an account. */
function debit(account: Account, amount: Money): Account {
  return { ...account, balance: account.balance - amount };
}
```

## Performative DSLs: builder chains as ceremony

**Bad (builder DSL for its own sake):**
```ts
const query = QueryBuilder
  .select('id', 'name')
  .from('users')
  .where('active', true)
  .orderBy('name', 'asc')
  .limit(20)
  .build();
```

**Good:**
```ts
const query = buildQuery({
  select: ['id', 'name'],
  from: 'users',
  where: { active: true },
  orderBy: { field: 'name', direction: 'asc' },
  limit: 20,
});
```

## Internal DSLs that invent syntax

**Bad:**
```ts
pipeline()
  .step('fetch', () => fetchUser(id))
  .when(user => user.active, pipeline()
    .step('notify', user => sendEmail(user))
    .step('log', user => logger.info('notified', user))
  )
  .orElse(() => { throw new NotFoundError(id); })
  .run();
```

**Good:**
```ts
const user = await fetchUser(id);
if (!user.active) throw new NotFoundError(id);
await sendEmail(user);
logger.info('notified', user);
```
