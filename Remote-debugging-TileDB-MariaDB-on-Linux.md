# Remote debugging TileDB-MariaDB on Linux

## Using Ubuntu 18.04 on EC2
Select a folder to work: `~/workspace`

## Install prerequisites

```bash
sudo apt update
sudo apt upgrade
sudo apt install gosu pwgen tzdata gcc g++ build-essential libasan0 bison chrpath cmake gdb gnutls-dev libaio-dev libboost-dev libdbd-mysql libjudy-dev libncurses5-dev libpam0g-dev libpcre3-dev libreadline-gplv2-dev   libstemmer-dev libssl-dev libnuma-dev libxml2-dev lsb-release perl psmisc zlib1g-dev libcrack2-dev cracklib-runtime libjemalloc-dev libsnappy-dev liblzma-dev libzmq3-dev uuid-dev ccache git wget libcurl4 libcurl4-openssl-dev
rm -rf /var/lib/apt/lists/*
sudo apt update
```

## Clone required repositories

```bash
git clone https://github.com/TileDB-Inc/TileDB.git -b 2.0.0-rc2
git clone git@github.com:MariaDB/server.git -b 10.4
git clone git@github.com:TileDB-Inc/TileDB-MariaDB.git
```

## Build TileDB Core

* `~workspace/TileDB` is the location of cloned TileDB

```bash
cd TileDB
mkdir build && cd build
cmake -DTILEDB_VERBOSE=OFF -DTILEDB_S3=ON -DTILEDB_SERIALIZATION=ON -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=/usr ..
make -j4
sudo make install-tiledb
```

## Build MYTILE storage engine

* `~workspace/server` is the location of cloned MariaDB
* `~workspace/TileDB-MariaDB` is the location of cloned TileDB-MariaDB

```bash
cd ~/workspace/server/storage
ln -s ~/TileDB-MariaDB mytile
cd mytile
ls -lah
cd ~/workspace/server
mkdir builddir && cd builddir
CXXFLAGS="$CXXFLAGS -Wno-noexcept-type" cmake DPLUGIN_TOKUDB=NO -DPLUGIN_ROCKSDB=NO -DPLUGIN_MROONGA=NO -DPLUGIN_SPIDER=NO -DPLUGIN_SPHINX=NO -DPLUGIN_FEDERATED=NO -DPLUGIN_FEDERATEDX=NO -DPLUGIN_CONNECT=NO -DCMAKE_BUILD_TYPE=Debug -DPLUGIN_MYTILE=YES -DCMAKE_INSTALL_PREFIX=/opt/server -SWITH_DEBUG=1 -DWITH_EMBEDDED_SERVER=OFF ..
make -j4
find . -name ha_mytile.so
```
output: ./storage/mytile/ha_mytile.so

## Run tests

