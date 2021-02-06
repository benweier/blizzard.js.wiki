In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

Method parameters are encoded with `encodeURIComponent` for URL safety.

Methods with optional parameters will fallback to API endpoints that best match the provided parameters.

---

#### `profile`
```
({ region: 1 | 2 | 3; realm?: 1 | 2; profile?: number })
```

#### `metadata`
```
({ region: 1 | 2 | 3; realm: 1 | 2; profile: number })
```

#### `profileLadder`
```
({ region: 1 | 2 | 3; realm: 1 | 2; profile: number; id?: number })
```

#### `ladder`
```
({ region: 1 | 2 | 3; resource: 'grandmaster' | 'season' })
```

#### `account`
```
({ id: number })
```

#### `legacyProfile`
```
({ region: 1 | 2 | 3; realm: 1 | 2; profile: number; resource?: 'ladders' | 'matches' })
```

#### `legacyLadder`
```
({ region: 1 | 2 | 3; ladder: number })
```

#### `legacyAchievements`
```
({ region: 1 | 2 | 3 })
```

#### `legacyRewards`
```
({ region: 1 | 2 | 3 })
```

#### `league`
```
({ season: number; queue: number; teamType: 0 | 1; league: 0 | 1 | 2 | 3 | 4 | 5 | 6 })
```
