## Description

Adding `"moduleResolution": "node16"` or `"moduleResolution": "nodenext"` to your `tsconfig.json` will stop the transform from `import()` to `require()`.

## ESM

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "ESNext",
    "moduleResolution": "nodenext",
  },
}
```

```ts
import n2words from 'n2words/i18n/en.js'

console.log(n2words(100)) // "one hundred"
```

## CommonJS

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "CommonJS",
    "moduleResolution": "node16",
  },
}

```

```ts
import('n2words/i18n/EN.js').then(({default: n2words}) => {
    console.log(n2words(100)) // "one hundred"
})
```