# Remote debugging TileDB-MariaDB on Linux

## Using Ubuntu 24.04
Select a folder to work: `~/workspace`

### Install prerequisites

```bash
sudo apt update && sudo apt upgrade
sudo apt install gosu pwgen tzdata gcc g++ build-essential libasan0 bison chrpath cmake gdb gnutls-dev libaio-dev libboost-dev libdbd-mysql libjudy-dev libncurses5-dev libpam0g-dev libpcre3-dev libreadline-gplv2-dev   libstemmer-dev libssl-dev libnuma-dev libxml2-dev lsb-release perl psmisc zlib1g-dev libcrack2-dev cracklib-runtime libjemalloc-dev libsnappy-dev liblzma-dev libzmq3-dev uuid-dev ccache git wget libcurl4 libcurl4-openssl-dev
rm -rf /var/lib/apt/lists/*
sudo apt update
```

### Clone required repositories

The mariadb reference to checkout [should match what is currently used in CI](https://github.com/TileDB-Inc/TileDB-MariaDB/blob/master/.github/workflows/nightly.yaml#L22)

```bash
git clone https://github.com/TileDB-Inc/TileDB.git -b release-2.29
git clone git@github.com:MariaDB/server.git -b mariadb-11.0.2
git clone git@github.com:TileDB-Inc/TileDB-MariaDB.git
```

### Build TileDB Core

* `~/workspace/TileDB` is the location of cloned TileDB

```bash
cd TileDB
mkdir build && cd build
cmake -DTILEDB_VERBOSE=OFF -DTILEDB_S3=ON -DTILEDB_SERIALIZATION=ON -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j$(nproc --ignore=1)
sudo make install-tiledb
```

### Build MYTILE storage engine

* `~/workspace/server` is the location of cloned MariaDB
* `~/workspace/TileDB-MariaDB` is the location of cloned TileDB-MariaDB

```bash
cd ~/workspace/server/storage
ln -s ~/workspace/TileDB-MariaDB mytile
cd mytile
ls -lah
cd ~/workspace/server
mkdir builddir && cd builddir
CXXFLAGS="$CXXFLAGS -Wno-noexcept-type" cmake -DPLUGIN_TOKUDB=NO -DPLUGIN_ROCKSDB=NO -DPLUGIN_MROONGA=NO -DPLUGIN_SPIDER=NO -DPLUGIN_SPHINX=NO -DPLUGIN_FEDERATED=NO -DPLUGIN_FEDERATEDX=NO -DPLUGIN_CONNECT=NO -DCMAKE_BUILD_TYPE=Debug -DPLUGIN_MYTILE=YES -DCMAKE_INSTALL_PREFIX=/opt/server -DWITH_DEBUG=1 -DWITH_EMBEDDED_SERVER=OFF ..
make -j$(nproc --ignore=1)
find . -name ha_mytile.so
```
output: ./storage/mytile/ha_mytile.so

### Run tests

```bash
cd ~/workspace/server/builddir
./mysql-test/mysql-test-run --suite mytile
```

To run a single test:

```bash
./mysql-test/mysql-test-run --suite mytile <name of test, i.e data_types>
```

* `--debug` adds tracing which defaults to /tmp/mysqld.trace

* `--gdb`/`--lldb` or `--manual-gdb`/`--manual-lldb`, see `--help` for even more options

* `--manual-lldb` allows user to start the test server manually

### Use gdb server

#### Objectives:

* Run the mysql server with gdbserver localhost:6666 <path>/<to>/mysqld
* Use remote gdb in CLion to connect
* Connect from a local mysql client mysql and run queries by hand and use breakpoints in mariadb

##### Install mysql server

```bash
cd ~/workspace/server/builddir
sudo make install
```

Installs on /opt/server

##### Create a configuration file for mysql server

Example `$HOME/.my.cnf` for use of running:

```bash
cat ~/.my.cnf 
```

```
# Example mysql config file.
# You can copy this to one of:
# /etc/my.cnf to set global options,
# /mysql-data-dir/my.cnf to get server specific options or
# ~/my.cnf for user specific options.
#
# One can use all long options that the program supports.
# Run the program with --help to get a list of available options
# This will be passed to all mysql clients
[client]
socket=/tmp/mysql.sock
# Here is entries for some specific programs
# The following values assume you have at least 32M ram
# The MySQL server
[mysqld]
port=3306
socket=/tmp/mysql.sock
pid-file=/tmp/mariadb.pid
temp-pool
plugin-load=ha_mytile
default-storage-engine=aria
gdb
#debug
######### Fix the three following paths
# Where you want to have your database
datadir=/home/ubuntu/data/debug_mariadb
# Where you have your mysql/MariaDB source + sql/share/english
language=/opt/server/share/english
plugin_dir=/opt/server/lib/plugin
plugin-maturity=experimental
```

##### Create a folder to store mysql data

```bash
mkdir -p /home/ubuntu/data/debug_mariadb
```

##### One off mysql initilization

```bash
/opt/server/scripts/mysql_install_db
```

Data is written in `/home/ubuntu/data/debug_mariadb`

##### Start MariaDB Server with gdb server

```bash
gdbserver 0.0.0.0:6666 /opt/server/bin/mariadbd
```

##### Start MariaDB Client

If the client fails to connect to the server for any reason, it can be helpful to run `/opt/server/bin/mariadbd` from the previous section, without `gdbserver`.
The output produced will describe errors encountered that could result in a failed connection due to the socket not being created.

```bash
/opt/server/bin/mariadb
```

```
show engines;
set mytile_tiledb_config='vfs.s3.region=eu-central-1';
use test;
show create table `s3://eu-frankfurt-01/newsroom_2020`;
select * from `s3://eu-frankfurt-01/newsroom_2020` limit 1;
flush tables;
```

##### Use CLion to connect

* Open ~/workspace/server folder
* Edit configurations
    * Create new configuration: GDB Remote Debug
    * Target remote: IP:6666 
    * Sysroot: /
    * Path mappings
        * Remote: /home/ubuntu/server
        * Local: /Users/andreas/workspace/tiledb/server

##### Use GDB to connect

Optionally if working in a headless environment or based on preference you can attach with gdb.

`gdbserver` is not required for this approach, but it can be used by executing `(gdb) target remote 0.0.0.0:6666` _before_ subsequently running `(gdb) continue` to continue the process in GDB.

Below we connect directly, without `gdbserver`.

```bash
gdb /opt/server/bin/mariadbd
GNU gdb (Ubuntu 12.1-0ubuntu1~22.04.2) 12.1
Copyright (C) 2022 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<https://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from /opt/server/bin/mariadbd...
(gdb) run 
```

Once you execute the `run` command in GDB, you can launch a client and start to send queries.
Because of the values of `socket` in `~/.my.cnf` under both `[client]` and `[mysqld]` sections, the client will automatically know which socket to use for connecting to the server we just started in GDB.

```
/opt/server/bin/mariadb

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 14
Server version: 11.0.2-MariaDB-debug Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> 
```

When you see the prompt above, you are connected and ready to start executing queries.

## Using OSX

### Build MYTILE storage engine

```bash
CFLAGS="$CFLAGS -Wno-error=unused-variable -Wno-error=deprecated-copy -Wno-error=pessimizing-move -Wno-error=maybe-uninitialized -Wno-error=format-overflow -I/usr/local/include" CXXFLAGS="$CXXFLAGS -Wno-error=unused-variable -Wno-error=deprecated-copy -Wno-error=pessimizing-move -Wno-error=maybe-uninitialized -Wno-error=format-overflow -I/usr/local/include" cmake -DPLUGIN_TOKUDB=NO -DPLUGIN_ROCKSDB=NO -DPLUGIN_MROONGA=NO -DPLUGIN_SPIDER=NO -DPLUGIN_SPHINX=NO -DPLUGIN_FEDERATED=NO -DPLUGIN_FEDERATEDX=NO -DPLUGIN_CONNECT=NO -DCMAKE_BUILD_TYPE=Debug -DPLUGIN_MYTILE=YES -DCMAKE_INSTALL_PREFIX=/opt/server -SWITH_DEBUG=1 -DWITH_EMBEDDED_SERVER=OFF -DWITH_SSL=bundled ..
```

## Query Examples

Start the mariadb client and select the `test` DB for testing queries or reproductions.

```bash
/opt/server/bin/mariadb

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 3
Server version: 11.0.2-MariaDB-debug Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> use test;
Database changed
```

### Local

First, check the value of `datadir` in your `~/.my.cnf` and place the array directory there.

For the `~/.my.cnf` example used in this wiki, the array should exist at `/home/ubuntu/data/debug_mariadb/quickstart_sparse`

```
MariaDB [test]> show create table `quickstart_sparse`;
+-------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table             | Create Table                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
+-------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| quickstart_sparse | CREATE TABLE `quickstart_sparse` (
  `rows` int(11) NOT NULL `dimension`=1 `lower_bound`='1' `upper_bound`='4' `tile_extent`='4' `filters`='ZSTD=-1',
  `cols` int(11) NOT NULL `dimension`=1 `lower_bound`='1' `upper_bound`='4' `tile_extent`='4' `filters`='ZSTD=-1',
  `a` int(11) NOT NULL DEFAULT -2147483648,
  PRIMARY KEY (`rows`,`cols`)
) ENGINE=MyTile DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci `uri`='quickstart_sparse' `array_type`='SPARSE' `capacity`=10000 `cell_order`=ROW_MAJOR `tile_order`=ROW_MAJOR `coordinate_filters`='ZSTD=-1' `offset_filters`='ZSTD=-1' `validity_filters`='RLE' |
+-------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0.045 sec)
MariaDB [test]> select * from `quickstart_sparse`;
+------+------+---+
| rows | cols | a |
+------+------+---+
|    1 |    1 | 1 |
|    2 |    3 | 3 |
|    2 |    4 | 2 |
+------+------+---+
3 rows in set (0.018 sec)
```

### S3

```
MariaDB [test]> set mytile_tiledb_config="vfs.s3.aws_access_key_id=1234,vfs.s3.aws_secret_access_key=5678";

Query OK, 0 rows affected (0.000 sec)
MariaDB [test]> show create table `s3://bucket/arrays/quickstart_sparse`;
+--------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table                                      | Create Table                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
+--------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| s3://bucket/arrays/quickstart_sparse | CREATE TABLE `s3://bucket/arrays/quickstart_sparse` (
  `rows` int(11) NOT NULL `dimension`=1 `lower_bound`='1' `upper_bound`='4' `tile_extent`='4' `filters`='ZSTD=-1',
  `cols` int(11) NOT NULL `dimension`=1 `lower_bound`='1' `upper_bound`='4' `tile_extent`='4' `filters`='ZSTD=-1',
  `a` int(11) NOT NULL DEFAULT -2147483648,
  PRIMARY KEY (`rows`,`cols`)
) ENGINE=MyTile DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci `uri`='s3://bucket/arrays/quickstart_sparse' `array_type`='SPARSE' `capacity`=10000 `cell_order`=ROW_MAJOR `tile_order`=ROW_MAJOR `coordinate_filters`='ZSTD=-1' `offset_filters`='ZSTD=-1' `validity_filters`='RLE' |
+--------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0.585 sec)
```

### REST

Note that TileDB-Server will use `tiledb://workspace/teamspace/array_name` format.

Below is an example from debugging legacy REST using the `tiledb://namespace/array_name` format.

```
MariaDB [test]> set mytile_tiledb_config="rest.server_address=127.0.0.1:8181,rest.token=abcd";

Query OK, 0 rows affected (0.000 sec)
MariaDB [test]> show create table `tiledb://namespace/quickstart_sparse`;
```
