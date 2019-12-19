Primary keys are supported and are based on TileDB dimensions. There are three session variables for toggling support of condition pushdown, estimating records in the array on open and for dimensions as primary keys.

If conditions are not pushdown either with normal condition pushdow or index condition pushdown we fall back to pushdown the key scan conditions.


```
MariaDB [test]> explain select count(*), id FROM test1 GROUP BY id;
+------+-------------+----------------------+-------+---------------+---------+---------+------+---------+-------------+
| id   | select_type | table                | type  | possible_keys | key     | key_len | ref  | rows    | Extra       |
+------+-------------+----------------------+-------+---------------+---------+---------+------+---------+-------------+
|    1 | SIMPLE      | test1 | index | NULL          | PRIMARY | 8       | NULL | 1095000 | Using index |
+------+-------------+----------------------+-------+---------------+---------+---------+------+---------+-------------+
1 row in set (0.002 sec)
MariaDB [test]> explain select count(*), id FROM test1_no_keys GROUP BY id;
+------+-------------+------------------------------+------+---------------+------+---------+------+---------+---------------------------------+
| id   | select_type | table                        | type | possible_keys | key  | key_len | ref  | rows    | Extra                           |
+------+-------------+------------------------------+------+---------------+------+---------+------+---------+---------------------------------+
|    1 | SIMPLE      | test1_no_keys | ALL  | NULL          | NULL | NULL    | NULL | 1095000 | Using temporary; Using filesort |
+------+-------------+------------------------------+------+---------------+------+---------+------+---------+---------------------------------+
1 row in set (0.005 sec)
```

Notice that from the table which does not have primary keys mariadb does a temp table and file sort, where when we tell it the primary key it knows the uniqueness already and avoid a temp table and sort call.

Performance wise on my laptop with primary key indications mariadb does the group by in 2.4 seconds, without primary key it takes 3.5 seconds. This is will 1 million records which is 15MB on disk (so trivially small).

Pushdown now happens in 1 of 3 places. We can intercept the where clause directly (there is now a config option for enable/disable this, useful mostly for testing). We can also intercept "index conditions". Index conditions are like the main predicate conditions EXCEPT they have gone through the optimize cycle and are "limited to the fields of the index" (but we already limit ourselves to dimensions so doesn't matter to us).

Lastly if no condition was intercepted we will take a mariadb key scan request and convert it ranges. 

A key scan request can be something like WHERE dim1 = 1 and dim2 > 10  basically what we already have supported for pushdowns. The difference is sometimes mariadb wants to use key scans so it can enforce unique/sorting of results.

the difference in the DDL:
```
show create table zscore_factor1_local\G
*************************** 1. row ***************************
       Table: test1
Create Table: CREATE TABLE `test1` (
  `ID` int(11) NOT NULL `dimension`=1 `lower_bound`='0' `upper_bound`='250000' `tile_extent`='1',
  `DATE` int(11) NOT NULL `dimension`=1 `lower_bound`='0' `upper_bound`='22001231' `tile_extent`='7300',
  `attr1` double DEFAULT NULL,
  `attr2` text DEFAULT NULL,
  `attr3` text DEFAULT NULL,
  `attr4` text DEFAULT NULL,
  PRIMARY KEY (`ID`,`DATE`)
) ENGINE=MyTile DEFAULT CHARSET=latin1 `uri`='file:///home/seth/tiledb_arrays/test1' `array_type`='SPARSE' `capacity`=1000000 `cell_order`=ROW_MAJOR `tile_order`=ROW_MAJOR
1 row in set (0.000 sec)
MariaDB [test]> show create table zscore_factor1_local_no_keys\G
*************************** 1. row ***************************
       Table: test1_no_keys
Create Table: CREATE TABLE `test1_no_keys` (
  `ID` int(11) DEFAULT NULL `dimension`=1 `lower_bound`='0' `upper_bound`='250000' `tile_extent`='1',
  `DATE` int(11) DEFAULT NULL `dimension`=1 `lower_bound`='0' `upper_bound`='22001231' `tile_extent`='7300',
  `attr2` double DEFAULT NULL,
  `attr3` text DEFAULT NULL,
  `attr4` text DEFAULT NULL,
  `attr5` text DEFAULT NULL
) ENGINE=MyTile DEFAULT CHARSET=latin1 `uri`='file:///home/seth/tiledb_arrays/test1' `array_type`='SPARSE' `capacity`=1000000 `cell_order`=ROW_MAJOR `tile_order`=ROW_MAJOR
1 row in set (0.001 sec)
```

Simply for "primary keys" we just list dimensions in order. The user does not have to do anything to enable this, I've got it on by default.

Since we don't always want to enforce primary key uniqueness, there is a new config option `mytile_dimensions_are_primary_keys` which controls the behavior.


Also related is `mytile_compute_table_records` for computing the estimated records on table open. Record count can be an important factor in the optimizer for things like joins and group bys. However TileDB does not currently have fast (10s of millisecond level) and efficient way to do this so we make it optional (disabled by default) to preserve performance for small queries.