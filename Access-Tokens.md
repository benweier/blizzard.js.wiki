### _User_ Access Tokens

**Certain protected profile requests for World of Warcraft require a _user_ `token`** provisioned by the OAuth 2.0 [Authorization Code Flow](https://develop.battle.net/documentation/guides/using-oauth/authorization-code-flow). This is _outside the scope of `blizzard.js`_ and a OAuth library like [passport](https://github.com/jaredhanson/passport) with the [battle.net strategy](https://github.com/Blizzard/passport-bnet) is highly recommended.

### _Application_ Access Tokens

In most cases you shouldn't need to handle the application token yourself. Instantiating a game client with `createInstance` will fetch a token if the initial value is undefined, and refresh the token when it expires (typically valid for 24hrs).

If a token value is provided, the client will validate and refresh only if it's expired/invalid. Passing an optional callback function as the 2nd argument to `createInstance` will return the token object when it is refreshed, allowing you to listen for changes if you are managing the token state manually.

```js
const wowClient = await wow.createInstance(
  {
    key: BLIZZARD_CLIENT_ID,
    secret: BLIZZARD_CLIENT_SECRET,
  },
  (token) => {
    // {
    //   access_token: string
    //   token_type: 'bearer'
    //   expires_in: number (in seconds)
    // }
  },
)
```

To completely disable validating/refreshing the application token, pass `false` to the 2nd argument. By opting out of the default application token handling, it is your responsibility to manage application tokens as required with the available methods.

```js
const wowClient = await wow.createInstance(
  {
    key: BLIZZARD_CLIENT_ID,
    secret: BLIZZARD_CLIENT_SECRET,
  },
  false,
)
```

**Validate**

```js
const validateTokenRequest = await wowClient.validateApplicationToken({
  token: 'string',
})

// validateTokenRequest.data =>
// {
//   scope: [],
//   exp: number (in seconds),
//   authorities: [
//     {
//       authority: string,
//     },
//   ],
//   client_id: string,
// }
```

**Automatic Get & Set**

```js
await wowClient.refreshApplicationToken()
```

**Manual Get & Set**

```js
const getTokenRequest = await wowClient.getApplicationToken()

// getTokenRequest.data =>
// {
//   access_token: string,
//   token_type: 'bearer',
//   expires_in: number (in seconds),
// }

wowClient.setApplicationToken(getTokenRequest.data.access_token)
```
