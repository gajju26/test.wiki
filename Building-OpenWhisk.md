# Building OpenWhisk

The instructions provided below specify the steps to build Apache OpenWhisk on IBM z Systems for following distributions:
* Ubuntu (16.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building OpenWhisk 

#### 1.1) Install dependencies

* Ubuntu 16.04
```bash
sduo apt-get install openjdk-8-jdk git docker
```
#### 1.2) Download the source code
```bash
git clone https://github.com/apache/incubator-openwhisk.git
```
#### 1.3) Edit the following files
* `common/scala/Dockerfile`
```diff
@@ -1,4 +1,4 @@
-FROM buildpack-deps:trusty-curl
+FROM s390x/buildpack-deps:xenial-curl

 ENV DEBIAN_FRONTEND noninteractive

@@ -11,16 +11,18 @@ ENV VERSION 8
 ENV UPDATE 131
 ENV BUILD 11

-ENV JAVA_HOME /usr/lib/jvm/java-${VERSION}-oracle
+ENV JAVA_HOME /usr/lib/jvm/java-8-openjdk-s390x
 ENV JRE_HOME ${JAVA_HOME}/jre

-RUN curl --silent --location --retry 3 --cacert /etc/ssl/certs/GeoTrust_Global_CA.pem \
-  --header "Cookie: oraclelicense=accept-securebackup-cookie;" \
-  http://download.oracle.com/otn-pub/java/jdk/"${VERSION}"u"${UPDATE}"-b"${BUILD}"/d54c1d3a095b4ff2b6607d096fa80163/server-jre-"${VERSION}"u"${UPDATE}"-linux-x64.tar.gz \
-  | tar xz -C /tmp && \
-  mkdir -p /usr/lib/jvm && mv /tmp/jdk1.${VERSION}.0_${UPDATE} "${JAVA_HOME}" && \
-  apt-get autoclean && apt-get --purge -y autoremove && \
-  rm -rf /tmp/* /var/tmp/*
+RUN apt-get update && apt-get install -y openjdk-8-jdk

 RUN update-alternatives --install "/usr/bin/java" "java" "${JRE_HOME}/bin/java" 1 && \
   update-alternatives --install "/usr/bin/javac" "javac" "${JAVA_HOME}/bin/javac" 1 && \
```

* `core/actionProxy/Dockerfile`
```diff
@@ -1,5 +1,5 @@
 # Dockerfile for docker skeleton (useful for running blackbox binaries, scripts, or Python 3 actions) .
-FROM python:3.6.1-alpine
+FROM s390x/python:3.6.1-alpine3.6

 # Upgrade and install basic Python dependencies.
 RUN apk add --no-cache bash \
diff --git a/core/javaAction/Dockerfile b/core/javaAction/Dockerfile
index 93add0f..81ad84f 100644
--- a/core/javaAction/Dockerfile
+++ b/core/javaAction/Dockerfile
@@ -1,4 +1,4 @@
-FROM buildpack-deps:trusty-curl
+FROM s390x/buildpack-deps:xenial-curl

 ENV DEBIAN_FRONTEND noninteractive

@@ -11,16 +11,18 @@ ENV VERSION 8
 ENV UPDATE 131
 ENV BUILD 11

-ENV JAVA_HOME /usr/lib/jvm/java-${VERSION}-oracle
+ENV JAVA_HOME /usr/lib/jvm/java-8-openjdk-s390x
 ENV JRE_HOME ${JAVA_HOME}/jre

-RUN curl --silent --location --retry 3 --cacert /etc/ssl/certs/GeoTrust_Global_CA.pem \
-  --header "Cookie: oraclelicense=accept-securebackup-cookie;" \
-  http://download.oracle.com/otn-pub/java/jdk/"${VERSION}"u"${UPDATE}"-b"${BUILD}"/d54c1d3a095b4ff2b6607d096fa80163/server-jre-"${VERSION}"u"${UPDATE}"-linux-x64.tar.gz \
-  | tar xz -C /tmp && \
-  mkdir -p /usr/lib/jvm && mv /tmp/jdk1.${VERSION}.0_${UPDATE} "${JAVA_HOME}" && \
-  apt-get autoclean && apt-get --purge -y autoremove && \
-  rm -rf /tmp/* /var/tmp/*
+RUN apt-get update && apt-get install -y openjdk-8-jdk

 RUN update-alternatives --install "/usr/bin/java" "java" "${JRE_HOME}/bin/java" 1 && \
   update-alternatives --install "/usr/bin/javac" "javac" "${JAVA_HOME}/bin/javac" 1 && \
```
* `core/nodejs6Action/Dockerfile`
```diff
@@ -2,9 +2,9 @@ FROM nodejsactionbase

 # based on https://github.com/nodejs/docker-node
 ENV NODE_VERSION 6.9.1
-RUN curl -SLO "https://nodejs.org/dist/v$NODE_VERSION/node-v$NODE_VERSION-linux-x64.tar.gz" \
-  && tar -xzf "node-v$NODE_VERSION-linux-x64.tar.gz" -C /usr/local --strip-components=1 \
-  && rm "node-v$NODE_VERSION-linux-x64.tar.gz"
+RUN curl -SLO "https://nodejs.org/dist/v6.9.1/node-v6.9.1-linux-s390x.tar.gz" \
+  && tar -xzf "node-v$NODE_VERSION-linux-s390x.tar.gz" -C /usr/local --strip-components=1 \
+  && rm "node-v$NODE_VERSION-linux-s390x.tar.gz"


 # workaround for this: https://github.com/npm/npm/issues/9863
```

* `core/nodejsActionBase/Dockerfile`
```diff
@@ -1,4 +1,4 @@
-FROM buildpack-deps:trusty-curl
+FROM s390x/buildpack-deps:xenial-curl

 ENV DEBIAN_FRONTEND noninteractive
```

* `core/python2Action/Dockerfile`
```diff
@@ -1,5 +1,5 @@
 # Dockerfile for Python 2 actions, similar to the Python 3-based core/pythonAction
-FROM python:2.7.12-alpine
+FROM s390x/python:2.7.13-alpine3.6

 # Upgrade and install basic Python dependencies
 RUN apk add --no-cache \
```

* `core/swift3Action/Dockerfile`
```diff
@@ -1,6 +1,6 @@
 # Dockerfile for swift actions, overrides and extends ActionRunner from actionProxy
 # This Dockerfile is partially based on: https://github.com/swiftdocker/docker-swift/
-FROM buildpack-deps:trusty
+FROM s390x/buildpack-deps:xenial

 ENV DEBIAN_FRONTEND noninteractive

@@ -13,16 +13,16 @@ RUN apt-get -y purge \
  && apt-get -y install --fix-missing build-essential curl wget libicu-dev \
 \
 # Install zip for compiling Swift actions
- && apt-get -y install zip \
+ && apt-get -y install zip clang \
 \
 # Clean up
  && apt-get clean

 # Install clang manually, since SPM wants at least Clang 3-6
-RUN cd / &&\
-(curl -L -k http://llvm.org/releases/3.6.2/clang+llvm-3.6.2-x86_64-linux-gnu-ubuntu-14.04.tar.xz | tar xJ) &&\
-cp -r /clang+llvm-3.6.2-x86_64-linux-gnu-ubuntu-14.04/* /usr/ &&\
-rm -rf /clang+llvm-3.6.2-x86_64-linux-gnu-ubuntu-14.04

 RUN update-alternatives --install /usr/bin/g++ g++ /usr/bin/clang++ 20
 RUN update-alternatives --install /usr/bin/gcc gcc /usr/bin/clang 20
```

#### 1.4) Build OpenWhisk
```bash
cd openwhisk
sudo ./gradlew distDocker
```





