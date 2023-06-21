## Usage

```js
n2words(-100, {
  lang: 'nl',
  includeOptionalAnd: true
})
```

## Language specific options

### `nl`

* `includeOptionalAnd` (default `false`)
> Include "and" between numbers. E.g. 101 becomes "honderdeneen" instead of "hondereen". 1010 becomes "duizend en tien" instead of "duizend tien".
* `noHundredPairs` (default `false`)
> Do not pair cardinal values per hundreds. E.g. 1.1111 becomes "een komma duizend honderdenelf" instead of "een komma elfhonderd en elf"

### `tr`

* `dropSpaces` (default `false`)