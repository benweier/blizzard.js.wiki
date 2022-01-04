In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

All methods accept a second `headers` argument allowing an object of `{ [key: string]: string }` to be added to the request headers. For example, some requests can potentially return large response bodies and you might want to avoid this if the resource has not been updated between the previously observed state with a `If-Modified-Since` header. If a method does not accept an argument, or it's first argument is optional, pass `null | undefined` followed by a `headers` object, e.g. `token(null, { 'X-Header-Key': 'X-Header-Value' })`

Method parameters are encoded with `encodeURIComponent` for URL safety.

Methods with optional parameters will fallback to API endpoints that best match the provided parameters. e.g. `pvpSeason` with the signature `({ id?: number; resource?: 'leaderboard' | 'reward'; bracket?: string })` will fetch a season index if `id` is undefined regardless of whether `resource` and `bracket` are defined.

---

#### `accountProfile`
```
()
```

#### `accountCharacterProfile`
```
({ realm: number; character: number })
```

#### `accountCollections`
```
({ resource?: 'mounts' | 'pets' })
```

#### `characterAchievements`
```
({ realm: string; name: string; stats?: boolean })
```

#### `characterAppearance`
```
({ realm: string; name: string })
```

#### `characterCollections`
```
({ realm: string; name: string; resource?: 'mounts' | 'pets' })
```

#### `characterEncounters`
```
({ realm: string; name: string; resource?: 'dungeons' | 'raids' })
```

#### `characterEquipment`
```
({ realm: string; name: string })
```

#### `characterHunterPets`
```
({ realm: string; name: string })
```

#### `characterMedia`
```
({ realm: string; name: string })
```

#### `characterMythicKeystone`
```
({ realm: string; name: string; season?: number })
```

#### `characterProfessions`
```
({ realm: string; name: string })
```

#### `characterProfile`
```
({ realm: string; name: string; status?: boolean })
```

#### `characterPVP`
```
({ realm: string; name: string; bracket?: string })
```

#### `characterQuests`
```
({ realm: string; name: string; completed?: boolean })
```

#### `characterReputations`
```
({ realm: string; name: string })
```

#### `characterSoulbinds`
```
({ realm: string; name: string })
```

#### `characterSpecializations`
```
({ realm: string; name: string })
```

#### `characterStatistics`
```
({ realm: string; name: string })
```

#### `characterTitles`
```
({ realm: string; name: string })
```

#### `guild`
```
({ realm: string; name: string; resource?: 'activity' | 'achievements' | 'roster' })
```

#### `achievement`
```
({ id?: number; media?: boolean })
```

#### `achievementCategory`
```
({ id?: number })
```

#### `auctionHouse`
```
({ id: number })
```

#### `azeriteEssence`
```
({ id?: number; media?: boolean })
```

#### `azeriteEssenceSearch`
```
({ id: number; orderby?: string | string[]; page?: number })
```

#### `connectedRealm`
```
({ id?: number })
```

#### `connectedRealmSearch`
```
({ status: 'UP' | 'DOWN'; timezone?: string; orderby?: string | string[]; page?: number })
```

#### `covenant`
```
({ id: number; media?: boolean })
```

#### `soulbind`
```
({ id?: number })
```

#### `conduit`
```
({ id?: number })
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

#### `creatureSearch`
```
({ name: string; locale: Locales, orderby?: string | string[]; page?: number })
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

#### `journal`
```
({ resource: 'instance' | 'encounter' | 'expansion'; id?: number; media?: boolean })
```

#### `mediaSearch`
```
({ tag: string; orderby?: string | string[]; page?: number })
```

#### `modifiedCrafting`
```
({ resource?: 'category' | 'reagent'; id?: number })
```

#### `mount`
```
({ id?: number })
```

#### `mountSearch`
```
({ name: string; locale: Locales, orderby?: string | string[]; page?: number })
```

#### `mythicKeystone`
```
({ resource?: 'dungeon' | 'period' | 'season'; id?: number })
```

#### `mythicKeystoneAffix`
```
({ id?: number; media?: boolean })
```

#### `mythicKeystoneLeaderboard`
```
({ realm: number; dungeon?: number; period?: number })
```

#### `mythicRaidLeaderboard`
```
({ raid: string; faction: 'alliance' | 'horde' })
```

#### `pet`
```
({ id?: number; resource?: 'ability'; media?: boolean })
```

#### `playableClass`
```
({ id?: number; media?: boolean; pvpTalents?: boolean })
```

#### `playableRace`
```
({ id?: number })
```

#### `playableSpecialization`
```
({ id?: number; media?: boolean })
```

#### `powerType`
```
({ id?: number })
```

#### `profession`
```
({ id?: number; media?: boolean; skillTier?: number })
```

#### `recipe`
```
({ id: number; media?: boolean })
```

#### `pvpSeason`
```
({ id?: number; resource?: 'leaderboard' | 'reward'; bracket?: string })
```

#### `pvpTier`
```
({ id?: number; media?: boolean })
```

#### `quest`
```
({ id?: number; resource?: 'category' | 'area' | 'type' })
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

#### `reputation`
```
({ resource: 'faction' | 'tier'; id?: number })
```

#### `spell`
```
({ id: number; media?: boolean })
```

#### `spellSearch`
```
({ name: string; locale: Locales, orderby?: string | string[]; page?: number })
```

#### `talent`
```
({ id?: number; pvp?: boolean })
```

#### `techTalent`
```
({ id?: number; tree?: boolean; media?: boolean })
```

#### `title`
```
({ id?: number })
```

#### `token`
```
()
```
