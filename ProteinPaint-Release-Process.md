# Local Developer Tests
1. Load `http://localhost:3000/testrun.html` in your browser and click the `All unit tests`, then `All integration tests`. Check the browser console for test results. NOTE: Switching browser tabs while tests are running, may cause the browser to suspend active tests, causing those tests to timeout and confusingly fail.
2. Simulate the Docker build:
```bash
cd container
./pack.sh
./build.sh
./run.sh ppfull:latest # or ppserver:latest, requires minimal serverconfig.json like
```
example minimal serverconfig.json
```json
{
   "tpmasterdir": "...",
   "port": 3000,
   "genomes": [
      {
         "name": "hg19",
         "species": "human",
         "file": "./genome/hg19.js",
         "datasets": [
            {
               "name": "ClinVar",
               "jsfile": "./dataset/clinvar.hg19.js"
            }
         ]
      },
      {
         "name": "hg38",
         "species": "human",
         "file": "./genome/hg38.js",
         "datasets": [
            {
               "name": "ClinVar",
               "jsfile": "./dataset/clinvar.hg38.js"
            }
         ]
      }
   ],
   "backend_only": false,
   "URL": "http://localhost:3456"
}
```

You should see `Server started`, `healthcheck ok`, `genomes ok`, and optional `data ok` logged in your console. You may also run `docker logs pp` to inspect the server logs as generated within the container.  

# Github CI Tests
Check that the master branch has passed all unit and integration tests in the Actions tab.

# Update Release Notes
Add release notes to `release.txt`, commit, and push to github. These notes will be prepended to the CHANGELOG.md when the release action executes.

# Publish Packages
1. In the Github Actions tab, run the `Create Release` action. Typically, `minor` or `patch` should be chosen as the Release Type.
2. Optional: When creating a release for GDC, you should test the PP code integration with the GFF before publishing a new Docker image.
  - in the GFF repo edit the `@sjcrch/proteinpaint-client` entry in `[packages/portal-proto/package.json](https://github.com/NCI-GDC/gdc-frontend-framework/tree/develop/packages/portal-proto/package.json)` to loosely match the just released version
  - from the GFF project dir, run `PROTEINPAINT_API=https://localhost:3456 ./packages/portal-proto/src/features/proteinpaint/dev.sh unlink`
  - from the root directory of [the protein paint repo](https://github.com/stjude/proteinpaint) using the mkcert tool add the certificate using the command: `mkcert localhost.gdc.cancer.gov`
  - add the ssl-proxy.json file to the proteinpaint root dir. 
```json
{
  "GFF v2 proxy": {
    "source": 3010,
    "target": 3001,
    "hostname": "localhost.gdc.cancer.gov",
    "key": "localhost.gdc.cancer.gov-key.pem",
    "cert": "localhost.gdc.cancer.gov.pem"
  },
  "MyTool proxy": {
    "source": 3011,
    "target": 3000,
    "hostname": "localhost.gdc.cancer.gov",
    "key": "localhost.gdc.cancer.gov-key.pem",
    "cert": "localhost.gdc.cancer.gov.pem"
  }
}
```

  - from the root directory of [the protein paint repo](https://github.com/stjude/proteinpaint) run `local-ssl-proxy --config ssl-proxy.json`
  - Run the browser without cors
  - verify that the PP-based analysis tools works as expected in https://localhost.gdc.cancer.gov:3010/v2/analysis_page?app=
  - can also do `cd packages/portal-proto; npx jest src/features/proteinpaint/*.test.*; cd ../..; npx run lint`

# Publish Container
This release step is optional, run only when new backend code need to be deployed as container. In the Github Actions tab, 
1. Run the `Create Container Release` action
2. Run the `Publish Docker Image` action. Test the image on a folder that contains a `serverconfig.json` and optional dataset/genomes folders.
3. Update the ARG version in `sjpp/gdc/Dockerfile` to the numeric tag of the latest ppserver image.
4. From the sjpp/gdc dir, follow the README to create a self-contained build. 
5. Test the build with `./run.sh path/to/tpdir ppgdc:latest`.
6. If the container starts correctly with 'ok' messages, then commit the changes.
```sh
Waiting for server validation ...
Validation succeeded
Waiting for server startup ...
Server started
healthcheck ok
genomes ok
data ok
```
7. From the `sjpp` dir, run `./gdc/sync.sh`. TODO: change to submodule in sjpp, to not require this step
8. Go to you local clone of the `ppgdc` repo, commit the synced changes, and `git push`.
9. NOTE: A tag must be pushed to the ppgdc repo in order to trigger deployment using gitlab.