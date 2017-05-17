The instructions provided below specify the steps to create docker multi arch image using manifest tool.

### Prerequisites:
* Manifest tool(Refer [link](https://github.com/estesp/manifest-tool))
* Docker-Registry (Refer instructions mentioned [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Docker-Distribution))

_**Note:** The docker registry which will be used for storing docker images should support [v2.2 image specification](https://github.com/docker/distribution/blob/master/docs/spec/manifest-v2-2.md). Manifest tool to query/create manifest list objects in the Docker Registry v2.3 and above._

## Step 1: Pull docker image for different architectures and push to `myprivreg` registry
  ```bash
  docker pull s390x/busybox
  docker tag s390x/busybox:latest myprivreg:5000/busybox:s390x
  docker push myprivreg:5000/busybox:s390x
  docker pull busybox
  docker tag busybox:latest myprivreg:5000/busybox:amd64
  docker push myprivreg:5000/busybox:amd64
  ```
## Step 2: Create following `sample.yml` file
```bash
image: myprivreg:5000/busybox:latest
manifests:
  -
    image: myprivreg:5000/busybox:s390x
    platform:
      architecture: s390x
      os: linux
  -
    image: myprivreg:5000/busybox:amd64
    platform:
      architecture: amd64
      os: linux
```

## Step 3: Run manifest tool as shown below

```bash
./manifest-tool push from-spec sample.yml
```
The above command will create docker image `myprivreg:5000/busybox:latest` in the docker registry. If we try to pull this docker image from different architectures (s390x or amd64) then docker image supporting for respective platfor will get pulled.
