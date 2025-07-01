**_This page contains draft content. Thank you for your patience as we make updates._**

Instructions:
1. pull a pinned docker image version (pulling our latest published image may break their usage)
2. download the reference/support files so they can run the container
3. create a dataset js file (similar to `server/dataset/termdb.test.ts` (or `.js` so no need to transpile, but we'd support `.ts` later this year)
4. create a `serverconfig.json` (similar to `container/ci/serverconfig.json`) to mount to the container
5. use `./run.sh ppfull:latest` (or a pinned image version from our github repo) in container dir