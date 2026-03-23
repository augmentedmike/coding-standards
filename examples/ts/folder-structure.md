# Folder Structure and Junk Drawers Examples

## Technical-role folders are junk drawers

```
src/
  components/    ← what it is: a React component
  hooks/         ← what it is: a React hook
  utils/         ← what it is: useful somehow
  helpers/       ← what it is: helpful somehow
  services/      ← what it is: a service (?)
  types/         ← what it is: a TypeScript type
  constants/     ← what it is: a constant
```

None of these names tell you anything about the domain. The folder answers the wrong question. "What is it?" is answered by the file extension and the type system. The folder should answer: "What is it *about*?"

## Organize by domain, not by technical role

**Bad:**
```
src/
  components/
    UserCard.tsx
    InvoiceTable.tsx
    PaymentForm.tsx
    NavBar.tsx
    SubscriptionBadge.tsx
    Modal.tsx
  hooks/
    useUser.ts
    useInvoices.ts
    useSubscription.ts
    useModal.ts
  utils/
    formatCurrency.ts
    formatDate.ts
    validateEmail.ts
    validateCard.ts
```

**Good:**
```
src/
  billing/
    invoice-table.tsx
    payment-form.tsx
    use-invoices.ts
    format-currency.ts
    validate-card.ts
  subscriptions/
    subscription-badge.tsx
    use-subscription.ts
  users/
    user-card.tsx
    use-user.ts
    validate-email.ts
  shell/
    nav-bar.tsx
    modal.tsx
    format-date.ts
```

## Folder depth signals complexity — earn it

```
src/billing/payment-form.tsx         ← correct: billing concern
src/billing/forms/payment-form.tsx   ← probably fine if many forms exist
src/billing/forms/payment/form.tsx   ← file named generically at the end of a specific path — wrong
src/modules/billing/ui/forms/payment/fields/card-number.tsx  ← earned only if this is genuinely that specific
```
