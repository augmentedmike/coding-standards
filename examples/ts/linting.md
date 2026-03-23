# Linting Examples

## ESLint for TypeScript

**Minimum config (`eslint.config.js`):**

```js
import tseslint from 'typescript-eslint';

export default tseslint.config(
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      // Complexity
      'complexity': ['error', 10],
      'max-lines': ['error', { max: 400, skipBlankLines: true, skipComments: true }],
      'max-depth': ['error', 4],
      '@typescript-eslint/cognitive-complexity': ['error', 15],

      // Code quality
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-unused-vars': 'error',
      '@typescript-eslint/consistent-type-imports': 'error',
      'no-console': 'warn',

      // Style
      '@typescript-eslint/explicit-module-boundary-types': 'error',
    },
  }
);
```

## Prettier for formatting

**Minimum config (`.prettierrc`):**

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2
}
```

## Lint in the editor, not just CI

For VS Code, add to `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

## Lint as a pre-commit gate

**`.husky/pre-commit`:**

```sh
npx lint-staged
```

**`lint-staged` config in `package.json`:**

```json
{
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,css}": "prettier --write"
  }
}
```

## Lint in CI

```yaml
# .github/workflows/lint.yml
name: Lint
on: [pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
```

**`package.json` scripts:**

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write ."
  }
}
```

## Suppression policy

**Bad:**
```ts
// eslint-disable-next-line @typescript-eslint/no-explicit-any
function process(data: any) { /* ... */ }
```

**Good:**
```ts
// eslint-disable-next-line @typescript-eslint/no-explicit-any -- third-party SDK returns untyped response shape
function process(data: any) { /* ... */ }
```
