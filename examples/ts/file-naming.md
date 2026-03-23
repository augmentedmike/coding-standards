# File Naming Examples

## Kebab-case everywhere

**Bad:**
```
UserService.ts
userService.ts
user_service.ts
UserService/index.ts
```

**Good:**
```
user-service.ts
user-service/index.ts
```

## Name files after what they export

**Bad:**
```
utils.ts          // exports 15 unrelated functions
helpers.ts        // exports 8 unrelated functions
types.ts          // exports 30 unrelated types
```

**Good:**
```
format-date.ts    // exports formatDate
subscription.ts   // exports the Subscription type and related helpers
payment-error.ts  // exports PaymentError
```

## Test file naming

**Bad:**
```
__tests__/UserService.test.ts
tests/user_service_spec.ts
```

**Good:**
```
user-service.test.ts   // next to user-service.ts
```

## Directory naming

**Bad:**
```
src/
  Controllers/
  Services/
  Models/
  Utils/
```

**Good:**
```
src/
  billing/
  auth/
  notifications/
  shared/
```
