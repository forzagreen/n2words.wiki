# Requirements

ES2020 is the minimum target for BigInt support.

## Example

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "nodenext",
  },
}
```

```ts
import n2words from 'n2words/i18n/en.js'

console.log(n2words(100)) // "one hundred"
```

### CommonJS

```ts
import('n2words/i18n/en.js').then(({default: n2words}) => {
    console.log(n2words(100)) // "one hundred"
})
```

# Typings

The library exports the `N2WordsOptions` type for type-safe options:

```typescript
import n2words, { type N2WordsOptions } from 'n2words'

const options: N2WordsOptions = {
  lang: 'fr',
  // Additional language-specific options can be passed
  extra: { feminine: true }
}

const result: string = n2words(42, options)
```

### N2WordsOptions Interface

```typescript
type N2WordsOptions = {
  lang?: string;           // Target language code (default: 'en')
  extra?: Record<string, any>;  // Language-specific options
}
```

## IDE Support

With the provided type definitions, your IDE will offer:

- ✅ Autocomplete for function parameters
- ✅ Type checking for language codes
- ✅ Inline documentation and examples
- ✅ Language-specific option suggestions
- ✅ Full IntelliSense support for `N2WordsOptions`

## Testing

Run the TypeScript smoke test to verify type safety:

```bash
npm run test:types
```

### What the Test Covers

The TypeScript smoke test (`test/typescript-smoke.ts`) dynamically verifies:

- ✅ Main module import with default and specified languages
- ✅ Language-specific subpath imports (all 29 languages)
- ✅ `N2WordsOptions` type usage and validation
- ✅ Support for number, string, and bigint inputs
- ✅ Decimal numbers and negative values
- ✅ Dynamic language discovery - automatically tests all available languages
- ✅ Type checking passes without errors

**Example output:**
```
=== TypeScript Smoke Test for n2words ===

Main module (default lang): forty-two
Main module with lang option: one hundred
Direct import (en): one hundred and twenty-three
...

=== Testing All Language Imports ===

✓ ar: اثنان وأربعون
✓ az: qırx iki
✓ en: forty-two
... (all 29 languages)

✅ TypeScript smoke test passed!
  - All 9 basic test cases returned strings
  - All 29 language imports work correctly
  - Main module import works
  - Language-specific subpath imports work
  - N2WordsOptions type exported and usable
  - Type checking passed
```

## Type Generation

To regenerate type definitions from JSDoc comments:

```bash
npm run build:types
```

This generates `.d.ts` files in the `types/` directory using TypeScript's declaration emitter from JSDoc annotations.