This document contains the steps for a MyTile release.

1. Make sure the version numbers in [`maria_declare_plugin`/`mysql_declare_plugin`](https://github.com/TileDB-Inc/TileDB-MariaDB/blob/16b9944497af858da9f6b6c1393a10cd9747fcca/mytile/ha_mytile.cc#L2570) are up to date.
2. Cut a tag based on master with the new version number
3. CI should build and push docker images with new version, verify CI completes successfully.

After release it is a good idea to update the version numbers of the plugin so all dev builds indicate the next release.