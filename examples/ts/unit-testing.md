# Unit and Functional Testing Examples

## Pure functions are trivially testable — design for it

**Bad:**
```ts
// Untestable without mocking the DB, clock, and logger
async function processExpiredSubscriptions(db: Database, logger: Logger): Promise<void> {
  const now = new Date();
  const expired = await db.subscriptions.find({ endDate: { $lt: now } });
  for (const sub of expired) {
    sub.status = 'expired';
    await db.subscriptions.save(sub);
    logger.info(`Expired: ${sub.id}`);
  }
}
```

**Good:**
```ts
/** Pure core: determines which subscriptions have expired. No I/O. */
export function findExpired(subscriptions: Subscription[], now: Date): Subscription[] {
  return subscriptions.filter(s => s.endDate < now);
}

/** Pure core: produces the updated subscription record. */
export function markExpired(subscription: Subscription): Subscription {
  return { ...subscription, status: 'expired' };
}

/** Imperative shell: orchestrates I/O. Thin — logic lives above. */
async function processExpiredSubscriptions(db: Database, logger: Logger): Promise<void> {
  const now = new Date();
  const all = await db.subscriptions.findAll();
  const expired = findExpired(all, now).map(markExpired);
  for (const sub of expired) {
    await db.subscriptions.save(sub);
    logger.info(`Expired: ${sub.id}`);
  }
}
```

## Test behavior at the boundary, not implementation inside it

**Bad:**
```ts
it('calls _normalize before _validate', () => {
  const spy = jest.spyOn(service as any, '_normalize');
  service.submit(input);
  expect(spy).toHaveBeenCalledBefore(validateSpy);
});
```

**Good:**
```ts
it('rejects input that contains control characters', () => {
  expect(() => service.submit('hello\x00world')).toThrow(ValidationError);
});

it('accepts well-formed input', () => {
  expect(service.submit('hello world')).toEqual(expectedResult);
});
```

## Mocks are a design smell — use them at the boundary only

**Bad:**
```ts
// Mocking internal business logic to test other internal business logic
const pricingMock = jest.mock('./pricing-engine');
const taxMock = jest.mock('./tax-calculator');
const discountMock = jest.mock('./discount-service');
// ... 30 more lines of setup
```

**Good:**
```ts
// Real objects, pure inputs, real outputs
it('applies discount before tax', () => {
  const order = buildOrder({ subtotal: 100, discountPct: 10, taxRate: 0.08 });
  expect(calculateTotal(order)).toBe(97.20);
});
```

## Tests are documentation

**Bad:**
```ts
it('test 1', () => { /* ... */ });
it('throws', () => { /* ... */ });
it('handles the edge case', () => { /* ... */ });
it('works correctly when given empty input', () => { /* ... */ });
```

**Good:**
```ts
describe('calculateTotal', () => {
  it('returns zero for an empty cart', () => { /* ... */ });
  it('applies percentage discounts before tax', () => { /* ... */ });
  it('throws RangeError when tax rate exceeds 1.0', () => { /* ... */ });
  it('rounds to two decimal places', () => { /* ... */ });
});
```

## One concept per test

**Bad:**
```ts
it('processes the order', () => {
  const result = processOrder(order);
  expect(result.status).toBe('confirmed');
  expect(result.invoice.total).toBe(108.00);
  expect(emailService.sent).toHaveLength(1);        // different concern
  expect(inventoryService.reserved).toContain(sku); // different concern
});
```

**Good:**
```ts
it('sets status to confirmed', () => {
  expect(processOrder(order).status).toBe('confirmed');
});

it('calculates invoice total with tax', () => {
  expect(processOrder(order).invoice.total).toBe(108.00);
});

it('sends a confirmation email', () => {
  processOrder(order);
  expect(emailService.sent).toHaveLength(1);
});

it('reserves inventory for each line item', () => {
  processOrder(order);
  expect(inventoryService.reserved).toContain(sku);
});
```

## Arrange, Act, Assert — and nothing else

```ts
it('refunds the difference when price drops after purchase', () => {
  // Arrange
  const order = createOrder({ price: 100 });
  const priceDropEvent = { newPrice: 80 };

  // Act
  const refund = applyPriceDrop(order, priceDropEvent);

  // Assert
  expect(refund.amount).toBe(20);
});
```

## Property-based testing for pure functions

```ts
import * as fc from 'fast-check';

it('sort is idempotent', () => {
  fc.assert(fc.property(
    fc.array(fc.integer()),
    (arr) => {
      const once = sortAscending(arr);
      const twice = sortAscending(once);
      expect(twice).toEqual(once);
    }
  ));
});

it('encode then decode is identity', () => {
  fc.assert(fc.property(
    fc.string(),
    (s) => expect(decode(encode(s))).toBe(s)
  ));
});
```

## TDD: test-driven development

```ts
// Step 1 — Red: define the behavior you want
it('rejects passwords shorter than 8 characters', () => {
  expect(() => validatePassword('abc')).toThrow(ValidationError);
});
// Run: FAIL (validatePassword doesn't exist yet)

// Step 2 — Green: minimum code to pass
export function validatePassword(password: string): void {
  if (password.length < 8) throw new ValidationError('too short');
}
// Run: PASS

// Step 3 — Refactor: clean without breaking
// (nothing to clean here — keep going with the next test)

// Next red: define the next behavior
it('rejects passwords without at least one digit', () => {
  expect(() => validatePassword('abcdefgh')).toThrow(ValidationError);
});
// Run: FAIL — add the rule, re-run, green, refactor, repeat
```
