## Description

Each language file is designed to run independently and thus you can include only the language files you need.

## Examples

### English only

```js
import n2words from 'n2words/i18n/EN.js'

n2words(100)
```

### Arabic only

```js
import n2words from 'n2words/i18n/AR.js'

n2words(100)
```

### English and Spanish

```js
import n2wordsEN from 'n2words/i18n/EN.js'
import n2wordsES from 'n2words/i18n/ES.js'

n2wordsEN(100)
n2wordsES(100)
```