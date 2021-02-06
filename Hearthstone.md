In addition to all parameters documented here, all API methods can accept `key`, `secret`, `token`, `origin`, `locale`, for cases where you need to use different values to the default instance.

Method parameters are encoded with `encodeURIComponent` for URL safety.

Methods with optional parameters will fallback to API endpoints that best match the provided parameters.

---

#### `cardSearch`
```
{
  attack?: number | number[]
  class?:
    | 'demonhunter'
    | 'druid'
    | 'hunter'
    | 'mage'
    | 'paladin'
    | 'priest'
    | 'rogue'
    | 'shaman'
    | 'warlock'
    | 'warrior'
    | 'neutral'
  collectible?: 0 | 1
  gameMode?: 'constructed' | 'battlegrounds' | 'arena' | 'duels'
  health?: number | number[]
  keyword?: string
  manaCost?: number | number[]
  minionType?: 'murloc' | 'demon' | 'mech' | 'elemental' | 'beast' | 'totem' | 'pirate' | 'dragon' | 'all'
  order?: 'asc' | 'desc'
  page?: number
  pageSize?: number
  rarity?: 'free' | 'common' | 'rare' | 'epic' | 'legendary'
  set?: string
  sort?: 'manaCost' | 'attack' | 'health' | 'name'
  textFilter?: string
  tier?: 1 | 2 | 3 | 4 | 5 | 6 | 'hero' | Array<1 | 2 | 3 | 4 | 5 | 6 | 'hero'>
  type?: 'hero' | 'minion' | 'spell' | 'weapon'
}
```

#### `card`
```
({ id: number | string })
```

#### `cardBacks`
```
{
  id?: number | string
  category?:
    | 'base'
    | 'fireside'
    | 'achieve'
    | 'heroes'
    | 'season'
    | 'legend'
    | 'esports'
    | 'game_license'
    | 'promotion'
    | 'pre_purchase'
    | 'blizzard'
    | 'golden'
    | 'events'
  order?: 'asc' | 'desc'
  sort?: string
  textFilter?: string
})
```

#### `deck`
```
({ code?: string; ids?: number | number[]; hero?: number })
```

#### `metadata`
```
({ type: 'sets' | 'setGroups' | 'types' | 'rarities' | 'classes' | 'minionTypes' | 'keywords' })
```
