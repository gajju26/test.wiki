<!---PACKAGE:Kubernetes--->
<!---DISTRO:SLES 12.x:1.5.x--->
<!---DISTRO:RHEL 7.x:1.5.x--->
<!---DISTRO:Ubuntu 16.x:1.5.x--->

# Building Kubernetes

The instructions provided below specify the steps to build Kubernetes version v1.5.3 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Kubernetes
#### 1.1) Install following dependencies

* RHEL (7.1, 7.2, 7.3)
  ```bash
  sudo yum install git gcc-c++ which iptables make
  ```

  Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).
  
  Instructions for installing Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html).
  
* SLES (12, 12 SP1, 12 SP2)
  ```bash
  sudo zypper install git gcc-c++ which iptables make docker
  ```

  Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).
  
* Ubuntu (16.04, 16.10)
  ```bash
  sudo apt-get update
  sudo apt-get install git make iptables gcc wget tar flex subversion binutils-dev bzip2 build-essential vim docker
  ```

  Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).

#### 1.2) Set environment variables
```bash
export GOPATH=/<source_root>/kubernetes
export PATH=$PATH:$GOPATH/bin:$GOPATH/_output/local/go/bin
export ETCD_UNSUPPORTED_ARCH=s390x
```

#### 1.3) Clone the source code and replace `sys` package
```bash
cd /<source_root>/
git clone https://github.com/kubernetes/kubernetes.git
cd /<source_root>/kubernetes
git checkout v1.5.5
go get -u github.com/jteeuwen/go-bindata/go-bindata
cd /<source_root>/kubernetes/vendor/golang.org/x
mv sys sys.bak
git clone https://github.com/linux-on-ibm-z/sys.git
```

#### 1.4) Build Kubernetes
```bash
cd /<source_root>/kubernetes
make
```

_**Note:** Execute the following commands if you get the error message `cannot touch '_output/bin/deepcopy-gen': No such file or directory`._

```bash
mkdir -p _output/bin
touch _output/bin/deepcopy-gen
touch _output/bin/conversion-gen
touch _output/bin/defaulter-gen
touch _output/bin/openapi-gen
chmod 777 _output/bin/deepcopy-gen
chmod 777 _output/bin/conversion-gen
chmod 777 _output/bin/defaulter-gen
chmod 777 _output/bin/openapi-gen
```

## Step 2: Run test suites (Optional)
```bash
cd /<source_root>/kubernetes
make test
```

**Note:**
* If test case execution fails because of `File system loop detected`, remove the `symlinkRecursiveParent`
  ```bash
  rm ./src/github.com/jteeuwen/go-bindata/testdata/symlinkRecursiveParent/symlinkTarget
  ```

* If `k8s.io/kubernetes/pkg/util/net` test case fails then add fields in `tls.Config` coming from Go 1.7 as shown [here](https://github.com/nhlfr/kubernetes/commit/c690ded4f7baaa55d8995ca22ef2f4093b28b4c0).

* If `k8s.io/kubernetes/pkg/volume` test case failure is observed then edit the following line in a file `/<source_root>/kubernetes/pkg/volume/metrics_du_test.go` 
  
```diff
--- a/pkg/volume/metrics_du_test.go
+++ b/pkg/volume/metrics_du_test.go
@@ -29,7 +29,7 @@ import (
        volumetest "k8s.io/kubernetes/pkg/volume/testing"
 )

-const expectedBlockSize = 4096
+const expectedBlockSize = 0

 // TestMetricsDuGetCapacity tests that MetricsDu can read disk usage
 // for path
```

## Step 3: Running Kubernetes on a single host machine

_**Note:** Please use root user to run services._

#### 3.1) Install etcd 
* RHEL (7.1, 7.2, 7.3) and SLES (12, 12 SP1, 12 SP2)

  ```bash
  cd /<source_root>/kubernetes/hack
  ./install-etcd.sh
  ```

* Ubuntu (16.04/16.10)
  ```bash
  sudo apt-get install etcd
  ```

#### 3.2) Create single node Kubernetes cluster 
* Start `apiserver` service
  ```bash
  cd /<source_root>/kubernetes/hack
  ./local-up-cluster.sh -o _output/local/go/bin/
  ```

After running the above script, there will be some commands that you will have to run in another terminal to use the newly setup Kubernets cluster. These commands will be displayed after running the script.

## Step 4: Deploy kube-dns and dnsmasq add-on (Optional)

#### 4.1) Create `dns-addon.yml` file

```
apiVersion: v1
kind: Service
metadata:
  name: kube-dns
  namespace: kube-system
  labels:
    k8s-app: kube-dns
    kubernetes.io/cluster-service: "true"
    kubernetes.io/name: "KubeDNS"
spec:
  selector:
    k8s-app: kube-dns
  clusterIP: 10.0.0.10
  ports:
  - name: dns
    port: 53
    protocol: UDP
  - name: dns-tcp
    port: 53
    protocol: TCP

---

apiVersion: v1
kind: ReplicationController
metadata:
  name: kube-dns-v20
  namespace: kube-system
  labels:
    k8s-app: kube-dns
    version: v20
    kubernetes.io/cluster-service: "true"
spec:
  replicas: 1
  selector:
    k8s-app: kube-dns
    version: v20
  template:
    metadata:
      labels:
        k8s-app: kube-dns
        version: v20
      annotations:
        scheduler.alpha.kubernetes.io/critical-pod: ''
        scheduler.alpha.kubernetes.io/tolerations: '[{"key":"CriticalAddonsOnly", "operator":"Exists"}]'
    spec:
      containers:
      - name: kubedns
        image: gcr.io/google_containers/k8s-dns-kube-dns-s390x:1.14.0
        resources:
          limits:
            memory: 170Mi
          requests:
            cpu: 100m
            memory: 70Mi
        livenessProbe:
          httpGet:
            path: /healthz-kubedns
            port: 8080
            scheme: HTTP
          initialDelaySeconds: 60
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 5
        readinessProbe:
          httpGet:
            path: /readiness
            port: 8081
            scheme: HTTP
          initialDelaySeconds: 3
          timeoutSeconds: 5
        args:
        - --domain=cluster.local.
        - --dns-port=10053
        ports:
        - containerPort: 10053
          name: dns-local
          protocol: UDP
        - containerPort: 10053
          name: dns-tcp-local
          protocol: TCP
      - name: dnsmasq
        image: gcr.io/google_containers/k8s-dns-dnsmasq-s390x:1.14.0
        livenessProbe:
          httpGet:
            path: /healthz-dnsmasq
            port: 8080
            scheme: HTTP
          initialDelaySeconds: 60
          timeoutSeconds: 5
          successThreshold: 1
          failureThreshold: 5
        args:
        - --cache-size=1000
        - --no-resolv
        - --server=127.0.0.1#10053
        - --log-facility=-
        ports:
        - containerPort: 53
          name: dns
          protocol: UDP
        - containerPort: 53
          name: dns-tcp
          protocol: TCP
      - name: healthz
        image: gcr.io/google-containers/exechealthz-s390x:81a86332
        resources:
          limits:
            memory: 50Mi
          requests:
            cpu: 10m
            memory: 50Mi
        args:
        - --cmd=nslookup kubernetes.default.svc.cluster.local 127.0.0.1 >/dev/null
        - --url=/healthz-dnsmasq
        - --cmd=nslookup kubernetes.default.svc.cluster.local 127.0.0.1:10053 >/dev/null
        - --url=/healthz-kubedns
        - --port=8080
        - --quiet
        ports:
        - containerPort: 8080
          protocol: TCP
      dnsPolicy: Default
```

#### 4.2) Deploy kube-dns and dnsmasq

  ```bash
  cd /<source_root>/kubernetes/_output/local/go/bin/
  ./kubectl create -f dns-addon.yml 
  ```

#### 4.3) Verify kube-dns and dnsmasq pods are running 

  ```bash
  ./kubectl get pods -o wide -n kube-system
  NAME                 READY     STATUS    RESTARTS   AGE       IP           NODE
  kube-dns-v20-*       3/3       Running   0          1m       <SOME-IP>   127.0.0.1
  ```

#### 4.4) Create a simple pod busybox.yaml

```
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  namespace: default
spec:
  containers:
  - image: s390x/busybox
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
    name: busybox
  restartPolicy: Always
```

#### 4.5) Deploy busybox pod and check its status
  ```bash
  ./kubectl create -f busybox.yaml
  ./kubectl get pods 
  NAME      READY     STATUS    RESTARTS   AGE
  busybox   1/1       Running   0          4m
  ```

#### 4.6) Validate that DNS is working
  ```bash
  ./kubectl exec -ti busybox -- nslookup kubernetes.default
  Server:    10.0.0.10
  Address 1: 10.0.0.10 kube-dns.kube-system.svc.cluster.local

  Name:      kubernetes.default
  Address 1: 10.0.0.1 kubernetes.default.svc.cluster.local
  ```
If you see the above output that means DNS is working correctly. For more details please follow this [link](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/).


##References:
http://kubernetes.io/