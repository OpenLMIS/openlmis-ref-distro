# OpenLMIS Reporting Stack

## Deploying to a Server
1. *Prerequisite:* You should first [deploy OpenLMIS](../README.md). OpenLMIS and the reporting stack must run on separate (virtual) machines. Your OpenLMIS instance should have HTTPS enabled to connect to the reporting stack.

2. *Prerequisite:* You should have a server with two domain names pointing to it, one for Superset and one for NiFi (e.g. `nifi.foo.openlmis.org` and `superset.foo.openlmis.org`). Ports 80 and 443 should be open on the server.

3. Configure OpenLMIS to authenticate with the reporting stack's components. If your OpenLMIS instance is using the `demo-data` spring profile, this is already setup.
  You need two users in OpenLMIS: one for Superset and one for NiFi. The instructions below describe how to set up these users ("OAuth User for Superset" and "OpenLMIS user with all permissions for Superset").

4. From this directory (`openlmis-ref-distro/reporting/`) on the server, copy and configure your settings.
  ```
  $ cp settings-sample.env settings.env
  ```
  * Edit `settings.env` to match your setup. Despite generating the passwords, you will likely need to change
   `VIRTUAL_HOST`, `TRUSTED_HOSTNAME`, `OL_BASE_URL` (to point to OpenLMIS) and `NIFI_DOMAIN_NAME` and `SUPERSET_DOMAIN_NAME` (which should point to the reporting stack).
  Details on all the environment variables are below.

5. Bring up the reporting stack by running [docker-compose](https://docs.docker.com/compose/) on the server:
  ```sh
  docker-compose up --build -d
  ```
  * You might, at times, want to take down the stack including all the created volumes. We recommend you do this if you ever change configurations in either the [./db](./db) or [./config](./config) directories:

  ```sh
  docker-compose down -v
  ```

6. The Superset webapp should now be running on your server. From your local browser, navigate to your Superset domain. You should be presented with a sign-in screen:
  <img src="./superset-login.png" alt="Superset sign-in screen, with the first provider button outlined in red" width="300px"/>

7. Click the arrow (outlined in red above) to select OpenLMIS OAuth provider. Then, click the "Sign In" button. Enter the credentials for your OpenLMIS user for Superset. On the next page, approve all the requested permissions. Now, when you navigate to the Superset domain, a dashboard should populate with data from your OpenLMIS instance.

8.  If you have an OpenLMIS user with the proper permissions, you can also log in to OpenLMIS and navigate to `https://<OpenLMIS Domain>/#!/reports/list` and then select a report that uses the reporting stack (e.g. stockouts) to access Superset from OpenLMIS. This will require authorizing Superset by following the on-screen instructions.

9. You should be able to access NiFi by navigating to the `NIFI_DOMAIN_NAME`, if you set it up.

## Upgrading Superset to a new version

Upgrading Superset to new version consist of two steps:
1. Updating configuration volume with latest Superset configuration and customization files.
1. Building and starting a new Docker image with the upgraded version.

##### Updating configuration volume

The `./upgrade-superset-config.sh` script can be used to update the configuration volume in one go. 
It must be executed on the Superset's Docker host system. 
The scripts starts a 'dummy' container linked ot the config volume, and copies (with override) the new content
of `./config/services/superset`.

##### Running new Docker image

There are no special considerations. 
Start and build the Docker image included in this project as described in **Deploying to a Server** section.

## Upgrading the reporting database

The tables in [OlmisCreateTableStatements.sql](./db/docker-entrypoint-initdb.d/templates/OlmisCreateTableStatements.sql) are created only when the reporting database starts on an empty volume, from the copy of that file in the `db-config-volume` volume, which is filled only when that volume is created. When a table changes there, an existing reporting database has to be changed by hand. The sink connectors do not alter tables, so when a table no longer matches its source, the connector's task fails.

##### Trade items linked to manufacturers

Reference Data links trade items to manufacturers: `referencedata.trade_items` has a `manufacturerid` column, and its `manufactureroftradeitem` may be empty. Against the old `kafka_trade_items` table the task of the `sink-referencedata` connector fails, and the reference data tables it carries stop syncing. Before or after upgrading Reference Data, run from this directory on the reporting server:

```sh
docker-compose exec -T db psql -v ON_ERROR_STOP=1 -U postgres -d open_lmis_reporting <<'EOF'
ALTER TABLE public.kafka_trade_items ADD COLUMN IF NOT EXISTS manufacturerid uuid;
ALTER TABLE public.kafka_trade_items ALTER COLUMN manufactureroftradeitem DROP NOT NULL;
EOF
```

If the task has already failed, restart it:

```sh
curl -X POST http://localhost:8083/connectors/sink-referencedata/tasks/0/restart
```

Within Kafka's log retention (7 days by default) the task resumes from the change it stopped at. After a longer outage, changes are missing and the reporting data has to be copied again. Recreating the stack with its volumes (`docker-compose down -v`, see **Deploying to a Server**) does that, but it also deletes Superset's own database, which is on the same database server: its dashboards, charts and users.

To show the new column in Superset, refresh its configuration (see **Updating configuration volume** above) and restart `superset`.

## OAuth User for Superset

In order to use user authentication in Superset by an OpenLMIS instance we need to create additional user in OpenLMIS.
It is the specific user with `authorizedGrantTypes` set to `authorization_code`

Example of a SQL statement creating that user (superset:changeme):
```
INSERT INTO auth.oauth_client_details (clientId,authorities,authorizedGrantTypes,clientSecret,"scope")
VALUES ('superset','TRUSTED_CLIENT','authorization_code','changeme','read,write');
```

Don't forget to set newly created user's credentials in settings.env. Example:
```
OL_SUPERSET_USER=superset
OL_SUPERSET_PASSWORD=changeme
```

## OpenLMIS user with all permissions for Superset

The ETL process conducted via NiFi requires a user which has all permissions (all program + supervisory node pairs) to read data from all requisitions in the system. It should not be a simple admin, because sometime it doesn't has all permissions (eg. for requisitions)

The simplest way to create that user is using the https://github.com/OpenLMIS/openlmis-refdata-seed tool.

Note: Created user must have an email address.


Don't forget to set newly created user's credentials in settings.env. Example:
```
OL_ADMIN_USERNAME=administrator
OL_ADMIN_PASSWORD=password
```

## Environment variables

The environment variables in `settings.env` have to be set to successfully run the reporting stack.
The sample settings file can be found [here](settings-sample.env). The sample file contains description of each field.

## Running Locally

* While it is possible to run the reporting stack locally, it is not entirely supported, and you cannot run both the reporting stack and OpenLMIS locally at the same time.
* It's easiest to access superset and nifi by leaving `.env` alone, and adding
    entries to our host's `/etc/hosts` file:
    ```
    127.0.0.1   nifi.local superset.local
    ```
