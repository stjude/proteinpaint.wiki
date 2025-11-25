# Background

A dataset in the ProteinPaint server may require user credentials to access certain features. A JSON Web Token (JWT) is used by an embedder portal to sign a payload of user access privileges such as user role, accessible cohort, and/or app features. This payload is decoded by the ProteinPaint server to determine the non-sensitive credentials that may be included in `/genomes` and `/termdbConfig` response payloads, and the data that may be included in a server response.

The automated steps below are implemented in `server/src/fakeTokens.js`.

# Generating Fake Tokens

To automatically generate fake tokens for a dataset (`dslabel`)
1. create a `serverconfig.dsCredentials` entry for the `dslabel`
2. create a `${fakeTokens.dir}/${dslabel}/payload.json` file with the expected data to be included in a JWT for the dataset. For example,
```json
{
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
3. Start the server with `npm run dev` or `npm start` from the `sjpp` dir. If `${fakeTokens.dir}/${dslabel}/fakeJwt.json` doesn't exist yet, then it will be generated from the entries in `payload.json`.
4. During startup in `serverconfig.debugmode`, entries from the detected `${fakeTokens.dir}/${dslabel}/fakeJwt.json` files will be added to `serverconfig.features.fakeTokens{}`.
5. The server response to `/genomes` route will include both manual and auto-generated entries in `serverconfig.features.fakeTokens{}`.

To refresh tokens, delete `${fakeTokens.dir}/${dslabel}/fakeJwt.json`, keep the `payload.json`, and restart the server.

# Generating Real Tokens

Embedder portals are expected to provide a real JWT using the `getDatasetAccessToken()` argument to `runproteinpaint()`. To generate a demonstration-only token in prod, using the dev process:
1. Temporarily create a strong password in the `serverconfig.dsCredentials[dslabel]` entry.
2. The server will restart and trigger steps #3-5 in the preceding section.
3. Copy the contents of `${fakeTokens.dir}/${dslabel}/fakeJwt.json` and paste as a `serverconfig.features.fakeTokens[dslabel]` entry in the prod environment.

