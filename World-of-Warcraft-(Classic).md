In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

Method parameters are encoded with `encodeURIComponent` for URL safety.

Methods with optional parameters will fallback to API endpoints that best match the provided parameters.

---

#### `connectedRealm`
```
({ id?: number })
```

#### `connectedRealmSearch`
```
({ status: 'UP' | 'DOWN'; timezone?: string; orderby?: string | string[]; page?: number })
```

#### `creature`
```
({ id: number; media?: boolean })
```

#### `creatureFamily`
```
({ id?: number; media?: boolean })
```

#### `creatureType`
```
({ id?: number })
```

#### `guildCrest`
```
({ resource: 'border' | 'emblem'; id: number })
```

#### `item`
```
({ resource?: 'class' | 'set'; id?: number; sub?: number; media?: boolean })
```

#### `itemSearch`
```
({ name: string; locale: Locales, orderby?: string | string[]; page?: number })
```

#### `mediaSearch`
```
({ tag: string; orderby?: string | string[]; page?: number })
```

#### `playableClass`
```
({ id?: number; media?: boolean; pvpTalents?: boolean })
```

#### `playableRace`
```
({ id?: number })
```

#### `powerType`
```
({ id?: number })
```

#### `realm`
```
({ slug?: string })
```

#### `realmSearch`
```
({ timezone?: string; orderby?: string | string[]; page?: number })
```

#### `region`
```
({ id?: number })
```

#### `token`
```
()
```
