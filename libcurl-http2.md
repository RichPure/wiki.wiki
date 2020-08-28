* 编译openssl脚本：
```
#!/bin/bash
 
if [ "`echo $MAC`" = "ARM32" ]
    then
    export LANG=en_US:zh_CN.UTF-8
    export LC_ALL=C
fi
NAME=`ls *.gz *.bz2 2>/dev/null`
echo build $NAME
INSTALL=$PWD/install
case $NAME in
    *.tar.gz)
        SRC=`basename $NAME .tar.gz`
        rm -rf $SRC
        tar xzf $NAME
        ;;
    *.tar.bz2)
        SRC=`basename $NAME .tar.bz2`
        rm -rf $SRC
        tar xjf $NAME
        ;;
esac
cd $SRC
export PATH=/opt/compiler/gcc-8.2/bin/:$PATH
 
CONFIG="./config --prefix=$INSTALL no-shared threads -fPIC"
$CONFIG
make -j 8
make install
 
cd $INSTALL/..
rm -rf output
mkdir output
cp -r $INSTALL/include output
cp -r $INSTALL/lib output
if test -s README; then
    cp README output/
fi
if test -s ChangeLog; then
    cp ChangeLog output/
fi
if which tree; then
    tree output
fi
```

* 编译nghttp2脚本：
```
#!/usr/bin/env bash
 
if [ "`echo $MAC`" = "ARM32" ]
    then
    export LANG=en_US:zh_CN.UTF-8
    export LC_ALL=C
fi
NAME=`ls *.gz *.bz2 2>/dev/null`
echo build $NAME
INSTALL=$PWD/install
case $NAME in
    *.tar.gz)
        SRC=`basename $NAME .tar.gz`
        rm -rf $SRC
        tar xzf $NAME
        ;;
    *.tar.bz2)
        SRC=`basename $NAME .tar.bz2`
        rm -rf $SRC
        tar xjf $NAME
        ;;
esac
cd $SRC
#使用 gcc8.2
export PATH=/opt/compiler/gcc-8.2/bin/:$PATH
 
CONFIG="./configure --prefix=$INSTALL --disable-shared"
$CONFIG
make -j 8
make install
 
cd $INSTALL/..
rm -rf output
mkdir output
cp -r $INSTALL/include output
cp -r $INSTALL/lib output
 
if test -s README; then
    cp README output/
fi
if test -s ChangeLog; then
    cp ChangeLog output/
fi
if which tree; then
    tree output
fi
```

* 编译libcurl脚本：
```
#!/usr/bin/env bash
 
if [ "`echo $MAC`" = "ARM32" ]
    then
    export LANG=en_US:zh_CN.UTF-8
    export LC_ALL=C
fi
NAME=`ls *.gz *.bz2 2>/dev/null`
echo build $NAME
INSTALL=$PWD/install
SSL_PATH=${PWD}/../openssl/
NGHTTP2_PATH=${PWD}/../nghttp2/
echo ssl_path=$SSL_PATH
echo nghttp2_path=$NGHTTP2_PATH
 
case $NAME in
 
    *.tar.gz)
        SRC=`basename $NAME .tar.gz`
        rm -rf $SRC
        tar xzf $NAME
        ;;
    *.tar.bz2)
        SRC=`basename $NAME .tar.bz2`
        rm -rf $SRC
        tar xjf $NAME
        ;;
esac
cd $SRC
#使用 gcc8.2
export PATH=/opt/compiler/gcc-8.2/bin/:$PATH
 
 
sh buildconf
CONFIG="./configure --prefix=$INSTALL --disable-shared --enable-static  --with-ssl=$SSL_PATH --with-nghttp2=$NGHTTP2_PATH  --without-libssh2 --without-libidn --without-zlib  --disable-ldap --disable-ldaps"
$CONFIG
 
make -j 8
make install
 
cd $INSTALL/..
rm -rf output
mkdir output
cp -r $INSTALL/include output
cp -r $INSTALL/lib output
 
if test -s README; then
    cp README output/
fi
if test -s ChangeLog; then
    cp ChangeLog output/
fi
if which tree; then
    tree output
fi
``` 

* 编译过程
```
mkdir openssl nghttp2 libcurl
#将对应 build.sh 和 源码包放入对应目录
cd openssl/
sh build.sh
mv output/* .
cd nghttp2/
sh build.sh
mv output/* .
cd libcurl
sh build.sh
mv output/* .
```