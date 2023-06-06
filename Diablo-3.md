In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

All methods accept a second `headers` argument allowing an object of `{ [key: string]: string }` to be added to the request headers. For example, some requests can potentially return large response bodies and you might want to avoid this if the resource has not been updated between the previously observed state with a `If-Modified-Since` header. If a method does not accept an argument, or it's first argument is optional, pass `null | undefined` followed by a `headers` object, e.g. `token(null, { 'X-Header-Key': 'X-Header-Value' })`

Method parameters are encoded with `encodeURIComponent` for URL safety.

Methods with optional parameters will fallback to API endpoints that best match the provided parameters.

---

#### `act`
```
diablo.act({ id?: number })
```

#### `artisan`
```
diablo.artisan({ id: 'blacksmith' | 'jeweler' | 'mystic' })
```

#### `recipe`
```
diablo.recipe({ artisan: string; recipe: string })
```

#### `follower`
```
diablo.follower({ id: 'templar' | 'scoundrel' | 'enchantress' })
```

#### `characterClass`
```
diablo.characterClass({ id: 'barbarian' | 'crusader' | 'demon-hunter' | 'monk' | 'necromancer' | 'witch-doctor' | 'wizard' })
```

#### `characterSkill`
```
diablo.characterSkill({ class: 'barbarian' | 'crusader' | 'demon-hunter' | 'monk' | 'necromancer' | 'witch-doctor' | 'wizard'; skill: string })
```

#### `item`
```
diablo.item({ id: string })
```

#### `itemType`
```
diablo.itemType({ id?: string })
```

#### `accountProfile`
```
diablo.accountProfile({ account: string; hero?: string; resource?: 'items' | 'follower-items' })
```

#### `season`
```
diablo.season({ id?: number; leaderboard?: number })
```

#### `era`
```
diablo.era({ id?: number; leaderboard?: number })
```
