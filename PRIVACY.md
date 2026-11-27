# Databasement for TOS privacy policy

Databasement runs on your NAS. It stores local accounts, database connection settings and encrypted credentials, backup schedules, destinations, snapshots and job logs. Logs may contain database names, storage paths and troubleshooting information. The app-data directory contains the encryption key, local SQLite catalog and local backups configured under that directory. The package maintainer does not receive these records.

By default the package uses local application state and sends no analytics. Database hosts you configure receive authentication and backup requests. Optional cloud destinations, OAuth providers, remote agents and notification services receive the data and credentials required by the features that you configure. Docker Hub receives network and image pull metadata when Docker Engine retrieves the image. [Databasement configuration](https://david-crty.github.io/databasement/self-hosting/configuration/)

Control access through your NAS and Databasement accounts. Use appropriate retention policies, review and delete snapshots in Databasement, and remove any retained app-data files and copies when erasing the instance. The NAS administrator handles requests to access, change or delete local data. Omit credentials and backup contents from package support reports.
