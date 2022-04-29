# Liquibase

Liquibase is used to automate the change process of the database. 
Database changes can be defined in the changelog file so a history of database changes can be kept, rolled back and liquibase will also take care of changing the local and remote database.

Liquibase Developer Workflow:
1. Use your favorite IDE or editor to create a local changeset that contains the change. Refer to the [liquibase docs](https://docs.liquibase.com/start/getting-started-liquibase-yaml-windows.html) or the existing changesets on how to do so.
    - The changeLog files are in `marketplace-service/src/main/resources/liquibase`
    - The changeSet for now will happen in the `db.changelog-main.yml` file. For the future it is best practice to split changelog files by release and include them in the main.
    - As a best practice, there should be only one change per changeSet

2. Run the backend to trigger the `liquibase update` command through Maven. 
	- Alternatively the `liquibase update` can be run if the liquibase CLI is installed

3. Make the corresponding changes in the application code (i.e. entities, repositories etc.).
4. Test the new application code together with the database change.
5. Commit both the changeset and the application code to source control.
	- The github workflow will migrate the remote database if configured.
