In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

All methods accept a second `headers` argument allowing an object of `{ [key: string]: string }` to be added to the request headers. For example, some requests can potentially return large response bodies and you might want to avoid this if the resource has not been updated between the previously observed state with a `If-Modified-Since` header. If a method does not accept an argument, or it's first argument is optional, pass `null | undefined` followed by a `headers` object, e.g. `token(null, { 'X-Header-Key': 'X-Header-Value' })`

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
