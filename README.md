# SETUP 

1. Create DAP credentails from https://identity.instructure.com/login
2. Update .env DAP_CLIENT_ID and DAP_CLIENT_SECRET.
3. Make any desired changes to the Databse or PgAdmin settings
4. Create the docker containers, and wait for them to finish building

`docker-compose up --build -d`

5. Open PgAdmin (http://localhost:5050/), and login with the credentials from the .ENV file.
- When prompted, enter the password for the database (also in the ENV file)
- Right click servers and Register, server
- Give a name in the general tab, then navigate to Connection
- Host name/address is postgres (name of the container)
- Then enter the Port, Username, and Password, for the database, all from the .ENV file.
- Finally open that server and create a new database, provide the DB_NAME from the .ENV file, and click save.

6. Now that the database is connected, we can bash into the database-app container to pull the DAP information. Go back to a command line and enter

`docker exec -it database-app bash`
- Now that we are in the container we can initialize or sync data from the database.

- To initailize tables 

`dap initdb --connection-string $DAP_CONNECTION_STRING --namespace canvas --table users`

- Sync a single table

`dap syncdb --connection-string $DAP_CONNECTION_STRING --namespace canvas --table users`

- To fetch all tables, switch `--table users` to `--table all` (Takes a long time to run!)

7. To shutdown the containers
- Exit the database-app contaier with `exit`
- Then use `docker-compose down` to stop those containers. (database information is saved)

## Using the containers
After the database is set up, there is no need to rebuild the containers. Then can be started with
`docker-compose up -d`

Then either navigate into the database-app container to sync data or pull new tables, or open PgAdmin (http://localhost:5050/) to query information from the database.


## Resources 
- Getting started guide: https://developerdocs.instructure.com/services/dap/dap-cli-readme/dap-cli-getting-started 
- DAP ENV variables: https://developerdocs.instructure.com/services/dap/dap-cli-readme/dap-cli-reference/dap-cli-reference-env-vars
- DAP Schema: https://developerdocs.instructure.com/services/dap/dap-cli-readme/dap-cli-reference/dap-cli-reference-schema
- Reference: https://developerdocs.instructure.com/services/dap/dap-cli-readme/dap-cli-reference
