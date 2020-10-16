This document contains the steps for a MyTile release.

1. Update the version in [`maria_declare_plugin`/`mysql_declare_plugin`](https://github.com/TileDB-Inc/TileDB-MariaDB/blob/16b9944497af858da9f6b6c1393a10cd9747fcca/mytile/ha_mytile.cc#L2570)
2. Cut a tag based on master with the new version number
3. CI should build and push docker images with new version, verify CI completes successfully.