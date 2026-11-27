# Databasement for TOS 7

This package runs Databasement 1.10.12 with a local SQLite catalog and the built-in backup worker and scheduler.

1. Install the package for your NAS architecture and open Databasement from App Center. The web UI listens on port 19270. On a trusted network, create the first administrator account before making the port reachable by other users.
2. Open Volumes and set up a local volume using /data/backups. You can add other destinations in the app.
3. Open Database Servers. Add a database that the Databasement container can reach, then choose the databases to back up, the destination, retention and schedule.
4. Run a backup and open Snapshots to confirm completion and download the resulting file.

The app-data directory holds its SQLite catalog, installation-specific encryption key and local backups. Keep the app-data directory and its backups private. Back up the catalog and .tos-app-key together, because the key is required to open stored credentials and backups encrypted with that key. For remote agent or OAuth use, configure the public app URL on your deployment.

[Privacy policy](PRIVACY.md) · [Databasement documentation](https://david-crty.github.io/databasement/) · [Upstream source and license](https://github.com/David-Crty/databasement)
