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
@@ -1,51 +1,51 @@
 # Dockerfile for swift actions, overrides and extends ActionRunner from actionProxy
 # This Dockerfile is partially based on: https://github.com/swiftdocker/docker-swift/
-FROM buildpack-deps:trusty

-ENV DEBIAN_FRONTEND noninteractive

-# Upgrade and install basic Python dependencies
-RUN apt-get -y purge \
- && apt-get -y update \
- && apt-get -y install --fix-missing python2.7 python-gevent python-flask \
-\
-# Upgrade and install Swift dependencies
- && apt-get -y install --fix-missing build-essential curl wget libicu-dev \
-\
-# Install zip for compiling Swift actions
- && apt-get -y install zip \
-\
-# Clean up
- && apt-get clean
+# Base Image
+FROM s390x/ubuntu:16.04

-# Install clang manually, since SPM wants at least Clang 3-6
-RUN cd / &&\
-(curl -L -k http://llvm.org/releases/3.6.2/clang+llvm-3.6.2-x86_64-linux-gnu-ubuntu-14.04.tar.xz | tar xJ) &&\
-cp -r /clang+llvm-3.6.2-x86_64-linux-gnu-ubuntu-14.04/* /usr/ &&\
-rm -rf /clang+llvm-3.6.2-x86_64-linux-gnu-ubuntu-14.04
+# The author
+MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

-RUN update-alternatives --install /usr/bin/g++ g++ /usr/bin/clang++ 20
-RUN update-alternatives --install /usr/bin/gcc gcc /usr/bin/clang 20
+# Install dependencies
+RUN apt-get update && apt-get -y install autoconf libtool git cmake ninja-build python \
+    python-dev python3-dev uuid-dev libicu-dev \
+    icu-devtools libbsd-dev libedit-dev libxml2-dev \
+    libsqlite3-dev swig libpython-dev libncurses5-dev \
+    pkg-config libcurl4-openssl-dev && \
+    cd $HOME && git clone https://github.com/mackyle/blocksruntime && \
+    cd blocksruntime && ./buildlib && env prefix=/usr ./installlib && \
+    cd $HOME && apt-get install -y bison flex texinfo && git clone git://sourceware.org/git/binutils-gdb.git && \
+    cd binutils-gdb && git checkout tags/binutils-2_27 && ./configure --prefix=/opt/binutils-2.27 --enable-gold && \
+    make && make install && export PATH=/opt/binutils-2.27/bin:$PATH && \
+    cd $HOME && mkdir llvm && cd llvm && git clone https://github.com/linux-on-ibm-z/llvm.git && \
+    cd llvm && git checkout llvm-for-swift-3.0 && cd tools && git clone https://github.com/linux-on-ibm-z/clang.git && \
+    cd clang && git checkout clang-for-swift-3.0 && cd ../../projects && git clone https://github.com/linux-on-ibm-z/compiler-rt.git && \
+    cd compiler-rt && git checkout compiler-rt-for-swift-3.0 && cd ../.. && cd $HOME/llvm && mkdir build && cd build && \
+    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/llvm \
+      -DPYTHON_INCLUDE_DIR=/usr/include/python2.7 \
+      -DPYTHON_LIBRARY=/usr/lib/python2.7/config-s390x-linux-gnu/libpython2.7.so \
+      -DCURSES_INCLUDE_PATH=/usr/include \
+      -DCURSES_LIBRARY=/usr/lib/s390x-linux-gnu/libncurses.so \
+      -DCURSES_PANEL_LIBRARY=/usr/lib/s390x-linux-gnu/libpanel.so \
+      ../llvm && make -j4 && make check && make install && \
+    export PATH=/opt/llvm/bin:$PATH && git config --global user.email "you@example.com" && git config --global user.name "Your Name" && cd $HOME && mkdir swift30 && cd swift30 && git clone https://github.com/apple/swift.git && cd swift && \
+    ./utils/update-checkout --clone --tag swift-3.0.1-RELEASE && rm -f ./utils/swift_build_support/__init__.pyc && \
+    cd ../swift-corelibs-libdispatch && git submodule init && git submodule update --recursive && cd ../swift && \  
+    cd ../swiftpm && git cherry-pick ad3228bea5c4919c476e17ae6beca079f1a7845f &&
+    mkdir /root/mydestdir && export MYDESTDIR=/root/mydestdir && \
+    cd $HOME/swift30/swift && ./utils/build-script -j 4 -r \
+        --foundation --xctest --llbuild --swiftpm --libdispatch -- \
+        --verbose-build=1 \
+        --install-swift --install-foundation --install-xctest --install-llbuild --install-swiftpm --install-libdispatch \
+        --swift-install-components='autolink-driver;compiler;clang-builtin-headers;stdlib;sdk-overlay;license' \
+        --build-swift-static-stdlib=1 \
+        --install-prefix=/usr \
+        --install-destdir=$MYDESTDIR && apt-get clean

-# Install Swift keys
-RUN wget --no-verbose -O - https://swift.org/keys/all-keys.asc | gpg --import - && \
-    gpg --keyserver hkp://pool.sks-keyservers.net --refresh-keys Swift
-
-# Install Swift Ubuntu 14.04 Snapshot
-#https://swift.org/builds/swift-3.0.1-release/ubuntu1404/swift-3.0.1-RELEASE/swift-3.0.1-RELEASE-ubuntu14.04.tar.gz
-
-ENV SWIFT_VERSION 3.0.2
-ENV SWIFT_RELEASE_TYPE RELEASE
-ENV SWIFT_PLATFORM ubuntu14.04
-
-RUN SWIFT_ARCHIVE_NAME=swift-$SWIFT_VERSION-$SWIFT_RELEASE_TYPE-$SWIFT_PLATFORM && \
-    SWIFT_URL=https://swift.org/builds/swift-$SWIFT_VERSION-$(echo "$SWIFT_RELEASE_TYPE" | tr '[:upper:]' '[:lower:]')/$(echo "$SWIFT_PLATFORM" | tr -d .)/swift-$SWIFT_VERSION-$SWIFT_RELEASE_TYPE/$SWIFT_ARCHIVE_NAME.tar.gz && \
-    echo $SWIFT_URL && \
-    wget --no-verbose $SWIFT_URL && \
-    wget --no-verbose $SWIFT_URL.sig && \
-    gpg --verify $SWIFT_ARCHIVE_NAME.tar.gz.sig && \
-    tar -xzf $SWIFT_ARCHIVE_NAME.tar.gz --directory / --strip-components=1 && \
-    rm -rf $SWIFT_ARCHIVE_NAME* /tmp/* /var/tmp/*
+# Set environment variables
+ENV MYDESTDIR=/root/mydestdir
+ENV PATH=$MYDESTDIR/usr/bin:/opt/llvm/bin:/opt/binutils-2.27/bin:$PATH

 # Add the action proxy
 RUN mkdir -p /actionProxy
@@ -58,7 +58,6 @@ ADD buildandrecord.py /swift3Action
 ADD swift3runner.py /swift3Action
 ADD spm-build /swift3Action/spm-build

-
 # Build kitura net
 RUN touch /swift3Action/spm-build/main.swift
 RUN python /swift3Action/buildandrecord.py; rm /swift3Action/spm-build/.build/release/Action
```

* `tools/cli/Dockerfile`
```diff
@@ -1,4 +1,4 @@
-FROM golang:1.8
+FROM s390x/golang:1.8
```


#### 1.4) Build OpenWhisk
```bash
cd openwhisk
sudo ./gradlew distDocker
```





