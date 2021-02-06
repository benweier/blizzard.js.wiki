All game clients are available via their own import.

- **Diablo 3**: `blizzard.js/d3`
- **Hearthstone**: `blizzard.js/hs`
- **Starcraft 2**: `blizzard.js/sc2`
- **World of Warcraft (Retail)**: `blizzard.js/wow`
- **World of Warcraft (Classic)**: `blizzard.js/wow/classic`

---

Instantiate the client of your choice:

_With TypeScript & ES modules_

```js
import { createInstance } from 'blizzard.js/wow'

const wow = await createInstance({
  key: BLIZZARD_CLIENT_ID,
  secret: BLIZZARD_CLIENT_SECRET,
  origin: 'us', // optional
  locale: 'en_US' // optional
  token: {} // optional
})
```

_With CommonJS_

```js
const blizzard = require('blizzard.js')

const wow = await blizzard.wow.createInstance({
  key: BLIZZARD_CLIENT_ID,
  secret: BLIZZARD_CLIENT_SECRET,
  origin: 'us', // optional
  locale: 'en_US' // optional
  token: {} // optional
});
```
