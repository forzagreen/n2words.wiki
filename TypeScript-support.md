# Importing

If you are having trouble try adding `"moduleResolution": "node16"` or `"moduleResolution": "nodenext"` to your `tsconfig.json`.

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
    "moduleResolution": "nodenext",
  },
}

```

```ts
import('n2words/i18n/en.js').then(({default: n2words}) => {
    console.log(n2words(100)) // "one hundred"
})
```

# Typings

We offer generated typings within our NPM package. There is no need to create your own or use `// @ts-ignore` anymore. If you are having trouble with any of the typings feel free to open an issue here on GitHub and we'll be sure to resolve it.

# Minimal Testing Repo

I've created a minimal test repo so I can proactively monitor the state of importing in TypeScript. [You can check it out here](https://github.com/TylerVigario/n2words-typescript-test).