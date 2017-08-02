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
mkdir <source_root>/workspace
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

## Step 2: Create required docker images for deploying OpenWhisk
To deploy OpenWhisk on s390x it needs some docker images. 
#### 2.1) Create `apigateway` docker image
* Download `incubator-openwhisk-apigateway` code
```bash
cd <source_root>/workspace
git clone https://github.com/apache/incubator-openwhisk-apigateway.git
cd incubator-openwhisk-apigateway
git checkout 0.9.6
```

* Modify `Dockerfile`
```diff
@@ -4,7 +4,7 @@
 #
 # From https://hub.docker.com/_/alpine/
 #
-FROM alpine:latest
+FROM s390x/alpine:latest
```

```diff
@@ -16,7 +16,7 @@ RUN apk update \
 # openresty build
 ENV OPENRESTY_VERSION=1.9.7.3 \
     NAXSI_VERSION=0.53-2 \
-    PCRE_VERSION=8.37 \
+    PCRE_VERSION=8.40 \
     TEST_NGINX_VERSION=0.24 \
```

```diff
@@ -37,7 +37,8 @@ RUN  echo " ... adding Openresty, NGINX, NAXSI and PCRE" \
      && tar -zxf ./pcre-${PCRE_VERSION}.tar.gz \
      && tar -zxf ./naxsi-${NAXSI_VERSION}.tar.gz \
      && cd /tmp/api-gateway/openresty-${OPENRESTY_VERSION} \
+     && apk add git && cd bundle && rm -rf LuaJIT-2.1-20160108 && git clone https://github.com/linux-on-ibm-z/LuaJIT.git
&& cd LuaJIT && git checkout v2.1 && cd .. && mv LuaJIT LuaJIT-2.1-20160108 \
+     && cd /tmp/api-gateway/openresty-${OPENRESTY_VERSION} \
      && echo "        - building debugging version of the api-gateway ... " \
      && ./configure \
```

```diff
@@ -48,7 +49,8 @@ RUN  echo " ... adding Openresty, NGINX, NAXSI and PCRE" \
             --lock-path=${_localstatedir}/run/api-gateway.lock \
             --add-module=../naxsi-${NAXSI_VERSION}/naxsi_src/ \
-            --with-pcre=../pcre-${PCRE_VERSION}/ --with-pcre-jit \
             --with-stream \
```

```diff
@@ -86,7 +88,8 @@ RUN  echo " ... adding Openresty, NGINX, NAXSI and PCRE" \
             --lock-path=${_localstatedir}/run/api-gateway.lock \
             --add-module=../naxsi-${NAXSI_VERSION}/naxsi_src/ \
-            --with-pcre=../pcre-${PCRE_VERSION}/ --with-pcre-jit \
             --with-stream \
```

```diff
@@ -182,10 +185,11 @@ RUN \
     && chmod 755 /usr/local/bin/jq \
     && rm -rf /var/cache/apk/*

-RUN \
-    echo " ... installing dumb-init ... " \
-    && wget -O /usr/local/bin/dumb-init https://github.com/Yelp/dumb-init/releases/download/v1.2.0/dumb-init_1.2.0_amd64 \
-    && chmod +x /usr/local/bin/dumb-init
+RUN apk update && apk add dumb-init
```

```diff
@@ -193,11 +197,13 @@ ONBUILD COPY init.sh /etc/init-container.sh
 COPY . /etc/api-gateway
 RUN adduser -S nginx-api-gateway \
     && addgroup -S nginx-api-gateway
-ONBUILD COPY . /etc/api-gateway
+COPY . /etc/api-gateway
+COPY . /usr/local/api-gateway/

 EXPOSE 80 8080 8423 9000

 ENV LD_LIBRARY_PATH /usr/local/lib

-ENTRYPOINT ["/usr/local/bin/dumb-init", "--"]
+ENTRYPOINT ["/usr/bin/dumb-init", "--"]
 CMD ["/etc/init-container.sh"]
```

#### 2.2) Create `gliderlabs/registrator` docker image
* Download the source code
```bash
cd <source_root>/workspace
git clone https://github.com/gliderlabs/registrator.git
cd registrator
git checkout v7
```

* Modify `Dockerfile`
```diff
@@ -1,11 +1,12 @@
-FROM gliderlabs/alpine:3.2
+FROM s390x/golang:1.8
 ENTRYPOINT ["/bin/registrator"]

+ RUN mkdir -p /go/src/github.com/gliderlabs/
-RUN apk-install -t build-deps go git mercurial \
+RUN apt-get update && apt-get install -y build-essential git mercurial \
-       && rm -rf /go \
-       && apk del --purge build-deps
```

* Create`registrator` docker image
```bash
make build
```


#### 2.3) Create `Zookeeper` docker image
* Use the following Dockerfile to create s390x docker image `zookeeper:3.4.10`. Run `docker build -tag zookeeper:3.4.10 .` command to create the image.zookeeper:3.4.10 .`
```bash
# Base Image
FROM s390x/ubuntu:16.04

# The author
MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

ENV SOURCE_DIR=/tmp/source  PATH=$PATH:/opt/zookeeper/bin
WORKDIR $SOURCE_DIR

# Install the build dependencies
RUN apt-get update && apt-get install -y \
    ant \
    dh-autoreconf \
    git \
    libcppunit-dev \
    libcppunit-doc \
    libtool \
    make \
    openjdk-8-jdk \
    patch \
    wget \

# Download, build and install Apache ZooKeeper 
 && git clone https://github.com/apache/zookeeper \

# Build CPP unit test first
 && cd zookeeper \
 && git checkout tags/release-3.4.10 \
 && ant compile_jute  \
 && cd src/c \
 && ACLOCAL="aclocal -I /usr/share/aclocal" autoreconf -if \
 && wget https://issues.apache.org/jira/secure/attachment/12570030/mt_adaptor.c.patch \
 && patch src/mt_adaptor.c mt_adaptor.c.patch \
 &&  ./configure && make && make install \
 && make distclean \
 && cd ../.. \

# Build Apache ZooKeeper source code
 && ant jar \

# Copy default config file 
 && cp conf/zoo_sample.cfg conf/zoo.cfg \
 && cp -r $SOURCE_DIR/zookeeper /opt/zookeeper \
 
# Clean up of unused packages and source directory.
 && rm -rf $SOURCE_DIR \
 && apt-get remove -y \
    ant \
    dh-autoreconf \
    git \
    libcppunit-dev \
    libcppunit-doc \
    libtool \
    make \
    patch \
    wget \
 && apt-get autoremove -y \
 && apt autoremove -y \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

# Expose ports for Apache ZooKeeper
EXPOSE 2181 10524

# Start Apache ZooKeeper
CMD ["zkServer.sh","start-foreground"]
```

#### 2.4) Create `redis` docker image
* Use the following Dockerfile to create s390x docker image `redis:3.2.1`. Run `docker build -tag redis:3.2.1 .` command to create the image.
```bash
# Base image
FROM ubuntu:16.04

# The author
MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

# Install dependencies
RUN apt-get update && apt-get install -y gcc g++ make tcl git which 

# Clone redis repo and checkout 3.2.1 branch
RUN git clone --branch 3.2.1 https://github.com/antirez/redis.git && cd redis

# Build redis, run tests
RUN make distclean && make test && make install

# Expose redis-server port 6379
EXPOSE 6379

# Start redis-server on container run
CMD ["redis-server"]

# End of Dockerfile
```

#### 2.5) Create `kafka` docker image
* Download the source code
```bash
cd <source_root>/workspace
git clone https://github.com/ches/docker-kafka.git
cd docker-kafka
git checkout 0.10.0.1
```

* Replace Dockerfile content by the following content 
```bash
FROM s390x/ubuntu:16.04

# Author
MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

# The Scala 2.11 build is currently recommended by the project.
ENV KAFKA_VERSION=0.10.0.1 KAFKA_SCALA_VERSION=2.11 JMX_PORT=7203

RUN mkdir /data /logs

# Install dependencies
RUN apt-get update &&  apt-get install -y git wget unzip openjdk-8-jdk && wget https://services.gradle.org/distributions/gradle-2.5-bin.zip && unzip gradle-2.5-bin.zip

ENV PATH $PATH:/gradle-2.5/bin
ENV KAFKA_VERSION=0.10.0.1 KAFKA_SCALA_VERSION=2.11 JMX_PORT=7203
RUN mkdir /data /logs
WORKDIR /
# Download the required version of the Apache Kafka source
RUN git clone -b 0.10.0.1  https://github.com/apache/kafka && sed -i 's/1.1.1.7/1.1.2/' kafka/build.gradle && sed -i 's/Xss2m/Xss256m/' kafka/build.gradle && cd kafka && gradle && gradle jar

ADD config /kafka/config
ADD start.sh /start.sh
ENV PATH /kafka/bin:$PATH
EXPOSE 9092 ${JMX_PORT}
VOLUME [ "/data", "/logs" ]

CMD ["/start.sh"]

# This dockerfile does not have a CMD statement as the image is intended to be
# used as a base for building an application. If desired it may also be run as
# a container e.g. as shown in the header comment above.

# End of Dockerfile.
```

* Build `kafka` docker image using the command `docker build --tag=ches/kafka:0.10.0.1 .`

#### 2.6) For deployment modify some files of OpenWhisks related to ansible tasks
* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/apigateway/tasks/deploy.yml`
```diff
@@ -1,10 +1,10 @@
 ---
 # This role will install apigateway

-- name: "pull the openwhisk/apigateway image"
-  shell: "docker pull openwhisk/apigateway:{{ apigateway.version }}"
-  when: apigateway_local_build is undefined
-  retries: 3

 #temporary pinned to image 0.7.0 until apigateway fixes regressions
 - name: (re)start apigateway
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/cli/tasks/download_cli.yml`
```diff
@@ -5,7 +5,7 @@
 - name: "download cli (linux) to openwhisk home at {{ openwhisk_home }}"
   local_action: >
     get_url
-    url="https://{{ groups['edge'] | first }}/cli/go/download/linux/amd64/wsk"
+    url="https://{{ groups['edge'] | first }}/cli/go/download/linux/s390x/wsk"
     dest="{{ openwhisk_home }}/bin/wsk"
     mode=0755
     validate_certs=False
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/consul/tasks/deploy.yml`
```diff
@@ -24,9 +24,9 @@
     mode: 0777
   become: true

-- name: "pull the consul:{{ consul.version }} image"
-  shell: "docker pull consul:{{ consul.version }}"
-  retries: 3

 - name: (re)start consul server/agent
   docker_container:
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/controller/tasks/deploy.yml`
```diff
@@ -3,10 +3,10 @@

 - include: docker_login.yml

-- name: "pull the {{ docker_image_tag }} image of controller"
-  shell: "docker pull {{ docker_registry }}{{ docker_image_prefix }}/controller:{{ docker_image_tag }}"
-  when: docker_registry != ""
-  retries: 3

 - name: ensure controller log directory is created with permissions
   file:
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/couchdb/tasks/deploy.yml`
```diff
@@ -15,9 +15,9 @@
     volume_dir: "{{ instance.volume.fsmount | default( '/mnt/' + group_names|first, true ) }}:/usr/local/var/lib/couchdb"
   when: (block_device is defined) and (block_device in disk_status.stdout)

-- name: "pull the couchdb:{{ couchdb.version }} image"
-  shell: "docker pull couchdb:{{ couchdb.version }}"
-  retries: 3

 - name: (re)start CouchDB
   docker_container:
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/invoker/tasks/deploy.yml`
```diff
@@ -3,25 +3,25 @@

 - include: docker_login.yml

-- name: "pull invoker image with tag {{docker_image_tag}}"
-  shell: "docker pull {{docker_registry}}{{item}}:{{docker_image_tag}}"
-  with_items:
-    - '{{ docker_image_prefix }}/invoker'
-  when: docker_registry != ""
-  retries: 3

-- name: "pull runtime action images with tag {{docker_image_tag}}"
-  shell: "docker pull {{docker_registry}}{{docker_image_prefix}}/{{item}}:{{docker_image_tag}}"
-  with_items: "{{ runtimesManifest.runtimes.values() | sum(start=[]) | selectattr('deprecated', 'equalto',false)  | map(attribute='image.name') | list | unique }}"
-  when: docker_registry != ""
-  retries: 3

-- name: "pull blackboxes action images with tag {{docker_image_tag}}"
-  shell: "docker pull {{docker_registry}}{{docker_image_prefix}}/{{item.name}}:{{docker_image_tag}}"
-  with_items:
-    - "{{ runtimesManifest.blackboxes }}"
-  when: docker_registry != ""
-  retries: 3

 - name: determine docker root dir
   uri:  url="http://{{ inventory_hostname }}:{{ docker.port }}/info" return_content=yes
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/kafka/tasks/deploy.yml`
```diff
@@ -1,9 +1,9 @@
 ---
 # This role will install Kafka with Zookeeper in group 'kafka' in the environment inventory

-- name: "pull the zookeeper:{{ zookeeper.version }} image"
-  shell: "docker pull zookeeper:{{ zookeeper.version }}"
-  retries: 3

 - name: (re)start zookeeper
   docker_container:
@@ -22,14 +22,14 @@
   retries: 36
   delay: 5

-- name: "pull the ches/kafka:{{ kafka.version }} image"
-  shell: "docker pull ches/kafka:{{ kafka.version }}"
-  retries: 3
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/nginx/tasks/deploy.yml`
```diff
@@ -32,9 +32,9 @@
     mode: 0777
   become: true

-- name: "pull the nginx:{{ nginx.version }} image"
-  shell: "docker pull nginx:{{ nginx.version }}"
-  retries: 3

 - name: (re)start nginx
   docker_container:
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/roles/redis/tasks/deploy.yml`
```diff
@@ -1,9 +1,9 @@
 ---
 # This role will install redis

-- name: "pull the redis:{{ redis.version }} image"
-  shell: "docker pull redis:{{ redis.version }}"
-  retries: 3

 - name: (re)start redis
   docker_container:
```

* Modify `<source_root>/workspace/incubator-openwhisk/ansible/tasks/installOpenwhiskCatalog.yml`
```diff
@@ -29,6 +29,7 @@
     version: "{{ version }}"

 - name: install the catalog from the catalog location
-  shell: ./installCatalog.sh {{ catalog_auth_key }} {{ api_host }} {{ catalog_namespace }} {{ cli.path }} chdir="{{ catalog_location }}/packages"
+  shell: ./installCatalog.sh {{ catalog_auth_key }} {{ api_host }} {{ cli.path }} chdir="{{ catalog_location }}/packages"
   environment:
     OPENWHISK_HOME: "{{ openwhisk_home }}"
```

#### 2.7) Run following command to deploy OpenWhisk on a single host 
```bash
cd <source_root>/workspace/incubator-openwhisk/ansible
ansible-playbook prereq.yml
ansible-playbook setup.yml
ansible-playbook couchdb.yml
ansible-playbook initdb.yml
ansible-playbook wipe.yml
ansible-playbook apigateway.yml
ansible-playbook openwhisk.yml
ansible-playbook postdeploy.yml
```
