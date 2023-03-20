This installation option will require [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).
It will hide the details of pulling a prebuilt Docker image or building an image from a Dockerfile. It will also
hide which scripts are called to run a Docker image.

#### Custom Registry and Token 

There is a plan to use the default npmjs.com registry to host the ProteinPaint packages. Until then, 
the Github Packages registry will require an `.npmrc` file, in your home or current working directory,
with [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
and namespace entries:

```text
//npm.pkg.github.com/:_authToken=...                   # ignore this comment # pragma: allowlist secret
@stjude:registry=https://npm.pkg.github.com/
```

#### Install with npm

```bash
# for non-global installation in a folder
npm install @stjude/proteinpaint-container

# --- OR ---
# for global installation from any folder
npm install -g @stjude/proteinpaint-container
```

NOTE: The installation will trigger a Docker image build, which may take
approximately 10 minutes.

#### Usage

Example usage, where the current working directory has:
- a serverconfig.json, which has a `"URL": "http://localhost:[PORT]"` entry
(default PORT=3456, can be set to any valid, non-conflicting numeric port value)
- an optional dataset folder, containing js files of any serverconfig.genomes.datasets[]
entry that is not already included in proteinpaint/server/dataset 
- an optional public folder, containing any html page that embed proteinpaint views

```bash
# for a full portal with html pages
npx proteinpaint-container

# open the browser to your serverconfig.URL entry
# example routes to check, assuming serverconfig.URL=http://localhost:3456
# http://localhost:3456/healthcheck
# http://localhost:3456/genomes
# http://localhost:3456 should open the Proteinpaint landing page

# Hints:
# - inspect logs with 'docker logs pp'
# - ssh into the container with 'docker exec -it pp'
# - stop the container with 'docker stop pp'
```
