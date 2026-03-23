# Runtime: Bun over Node Examples

## Package management

**Bad:**
```sh
npm install
npm run dev
npx ts-node src/script.ts
```

**Good:**
```sh
bun install
bun run dev
bun src/script.ts
```

## Running TypeScript directly

**Bad:**
```sh
npx ts-node src/seed.ts
npx tsx src/seed.ts
node dist/seed.js  # required a compile step first
```

**Good:**
```sh
bun src/seed.ts
```

For scripts in `package.json`, this means no compile-then-run pattern for development tasks:

```json
{
  "scripts": {
    "seed": "bun src/seed.ts",
    "migrate": "bun src/migrate.ts"
  }
}
```

## Testing

**Bad:**
```sh
npm install --save-dev jest @types/jest ts-jest
# configure jest.config.ts
npx jest
```

**Good:**
```sh
bun test
bun test --watch
bun test src/billing
```

No configuration file required for basic use. For custom setup (coverage thresholds, test patterns), use `bunfig.toml`:

```toml
[test]
coverage = true
coverageThreshold = 80
```
