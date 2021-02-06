In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

Method parameters are encoded with `encodeURIComponent` for URL safety.

Methods with optional parameters will fallback to API endpoints that best match the provided parameters.

---

#### `act`
```
({ id?: number })
```

#### `artisan`
```
({ id: 'blacksmith' | 'jeweler' | 'mystic' })
```

#### `recipe`
```
({ artisan: string; recipe: string })
```

#### `follower`
```
({ id: 'templar' | 'scoundrel' | 'enchantress' })
```

#### `characterClass`
```
({ id: 'barbarian' | 'crusader' | 'demon-hunter' | 'monk' | 'necromancer' | 'witch-doctor' | 'wizard' })
```

#### `characterSkill`
```
({ class: 'barbarian' | 'crusader' | 'demon-hunter' | 'monk' | 'necromancer' | 'witch-doctor' | 'wizard'; skill: string })
```

#### `item`
```
({ id: string })
```

#### `itemType`
```
({ id?: string })
```

#### `accountProfile`
```
({ account: string; hero?: string; resource?: 'items' | 'follower-items' })
```

#### `season`
```
({ id?: number; leaderboard?: number })
```

#### `era`
```
({ id?: number; leaderboard?: number })
```
