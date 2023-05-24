# Local developer tests
1. Load `http://localhost:3000/testrun.html` in your browser and click the 'All unit tests', then 'All integration tests'. Check the browser console for test results.
2. Simulate the Docker build:
```bash
cd container
./pack.sh
./build.sh
./run.sh
```
You should see `Server started`, `healthcheck ok`, `genomes ok`, and `data ok` logged in your console. You may also run `docker logs pp` to inspect the server logs as generated within the container.  

# Github CI tests
Check that the master branch has passed all unit and integration tests in the Actions tab.

# Update release notes
Add release notes to `release.txt`, commit, and push to github. These notes will be prepended to the CHANGELOG.md when the release action executes.

# Create releases
In the Github Actions tab:
1. Run the `Create Release` action. Typically, `minor` or `patch` should be chosen as the Release Type.
  NOTE: When creating a release for GDC, you should test the PP code integration with the GFF before publishing a new Docker image.
  - edit the `@sjcrch/proteinpaint-client` entry in `packages/portal-proto/package.json` to loosely match the just released version
  - from the GFF project dir, run `./packages/portal-proto/src/features/proteinpaint/dev.sh unlink`
  - from the PP directory, run `local-ssl-proxy --config ssl-proxy.json --cert localhost.pem --key localhost-key.pem`
  - verify that the PP-backed analysis tools works as expected
2. Run the `Create Container Release` action
3. Run the `Publish Docker Image` action. Test the image on a folder that contains a `serverconfig.json` and optional dataset/genomes folders.