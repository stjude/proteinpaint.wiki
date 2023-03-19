This may be the easiest option to get started. However, it may require more Docker know-how
for customization.

```bash
TAG=latest # can change to a version number like 2.11.2
IMAGE_NAME=ghcr.io/stjude/ppfull:$TAG # may use ppserver:$TAG for server-only image
docker pull $IMAGE_NAME

# to test, make sure that your current working directory has
#
# - a serverconfig.json, which has a "URL": "http://localhost:[PORT]" entry 
#   (default PORT=3456, can be set to any valid, non-conflicting numeric port value)
#
# - an optional dataset folder, containing js files of any serverconfig.genomes.datasets[] entry
#   that is not already included in proteinpaint/server/dataset 
#   

# download the run script
wget https://raw.githubusercontent.com/stjude/proteinpaint/master/container/run.sh

chmod a+x run.sh
./run.sh $IMAGE_NAME
```

See the [Usage section](https://github.com/stjude/proteinpaint/blob/master/container/README.md) for farther instructions.