1. Install Docker and Docker Compose.
2. Create an app root directory - /app
3. If hosting multiple environments, create directories in it with environment name.
4. In that folder, create config and connectors directories. And then create web and worker in each of those.
5. Copy [compose.yaml](https://github.com/ednexusdata/broker-app/blob/main/scripts/compose.yaml) to the app root directory.
6. Copy [web appsettings.json](https://github.com/ednexusdata/broker-app/blob/main/docker/web/appsettings.json) and [worker appsettings.json](https://github.com/ednexusdata/broker-app/blob/main/docker/worker/appsettings.json) to their respective directories.
7. Download latest connector release, decompress, and place into connectors/{environment} directories.
8. Edit config files to match environment.
9. Create database
10. Run the latest schema migration for the [database type](https://github.com/ednexusdata/broker-app/tree/main/src/EdNexusData.Broker.Data/SchemaDump).