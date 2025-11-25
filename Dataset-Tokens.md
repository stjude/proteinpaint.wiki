# Background

A dataset in the ProteinPaint server may require user credentials to access certain features. A JSON Web Token (JWT) is used by an embedder portal to sign a payload of user access privileges such as user role, accessible cohort, and/or app features. This payload is decoded by the ProteinPaint server to determine the non-sensitive credentials that may be included in `/genomes` and `/termdbConfig` response payloads, and the data that may be included in a server response.

The automated steps below are implemented in `server/src/fakeTokens.js`.

# Generating Fake Tokens

To automatically generate fake tokens for a dataset (`dslabel`)
1. Create a `serverconfig.dsCredentials` entry for the `dslabel`.
2. Create a `serverconfig.features.demoJwtInputs` entry pointing to an absolute file path, where the example payloads will be exported.
2. Add an exported payload variable, named after a `dslabel`, to the `demoJwtInputs` file with the expected data to be included in a JWT for the dataset. For example,
```js
export const myDsLabel = {
  "public": {
    "datasets": [
      "ABC"
    ],
    "clientAuthResult": {
      "role": "public"
    }
  },
  "admin": {
    "email": "username@test.tld",
    "datasets": [
      "ABC", "XYZ"
    ],
    "clientAuthResult": {
      "role": "admin"
    }
  }
}
```

3. Start the server with `npm run dev` or `npm start` from the `sjpp` dir. The exported payloads from the `demoJwtInputs` file will be
validated.
4. The validated `demoJwtInputs` payloads will be used in the `/demoToken` route handler in `server/src/auth.js` to compute fake tokens by
role, on-demand.
4. When a dataset-specific html uses `proteinpaint/public/static/js/login.js`, it will make a request to the `/demoToken` route for a fresh
fake token by dslabel and role.

# Demo Tokens in Prod

To generate demo tokens in a prod environment, create an `/opt/data/pp/tp/demoJwtInputs.js` file, and set `serverconfig.features.demoJwtInputs` to `"/home/root/pp/cachedir/demoJwtInputs.js"`. From this file, make sure to only export
payloads for `dslabel`'s that require demo tokens. 

