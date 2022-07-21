# Data Model

The data model is designed to fulfill any demands of a marketplace.
So top categories and all field for offers and search requests are configurable.

## Tables

### Table : CATEGORY

This table defines a main category.

| Column      | Description         |
| ----------- | ------------------- |
| category_id | Primary Key         |
| key         | Key for translation |

### Table : SUBCATEGORY

This table defines a subcategory.

| Column         | Description         |
| -------------- | ------------------- |
| subcategory_id | Primary Key         |
| key            | Key for translation |
| category_id    | FK to CATEGORY      |

### Table : SUBCATEGORY_FIELD

This table defines a many to many relationship between SUBCATEGORY and FIELD.

| Column         | Description       |
| -------------- | ------------------|
| field_id       | FK to FIELD       |
| subcategory_id | FK to SUBCATEGORY |

### Table : FIELD

This table defines fields that can appear in a form.

| Column                   | Description                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| field_id                 | Primary Key                                                                                                         |
| field_type_definition_id | Determines what kind of [field](https://github.com/AkrosAG/Akros-Marketplace/wiki/Field-Type-Definitions) it is     |
| key                      | Key for translation                                                                                                 |
| min_value                | Minimum range to number field values.                                                                               |
| max_value                | Maximum range to number field values.                                                                               |
| sort_number              | Position order of field type in any lists or orders.                                                                |
| required                 | Indicates whether field Field is required to be none null / not nullable.                                           |
| searchable               | Indicates whether field will be displayed in the search dialog.                                                     |
| request                  | Indicates whether field will be displayed for requests                                                              |
| offer                    | Indicates whether field will be displayed for offers                                                                |
| creation                 | Indicates whether field will be displayed when creating topics                                                      |

### Table : FIELD_OPTION

This table defines the values of FIELD_TYPE when FIELD_TYPE_DEFINITION_ID is among the values of a select menu (Refer to [Field Type Definitions](https://github.com/AkrosAG/Akros-Marketplace/wiki/Field-Type-Definitions)). 

| Column          | Description                                                 |
| --------------- | ----------------------------------------------------------- |
| field_option_id | Primary Key                                                 |
| field_id        | FK to FIELD                                                 |
| key             | Key for translation                                         |
| sort_number     | Position order of field type choose in any lists or orders. |

### Table : ADVERTISER

This table defines the person of an offer or a search request. The current table is temporary until the user login functionality is completed.

| Column        | Description  |
| ------------- | ------------ |
| advertiser_id | Primary Key  |
| first_name    | First name   |
| last_name     | Last name    |
| email         | E-mail       |
| phone_number  | Phone-number |

### Table : TOPIC

This table defines the search request or the offer of an advertiser.

| Column           | Description                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| topic_id         | Primary Key                                                                                          |
| advertiser_id    | FK to ADVERTISER (currently always set to 1)                                                         |
| subcategory_id   | FK to SUBCATEGORY                                                                                    |
| valid_from       | Topic is valid from.                                                                                 |
| valid_to         | Topic is valid until.                                                                                |
| request_or_offer | Indicates whether topic is a request ("SEARCH") or an offer ("OFFER"). Can only be those two values. |

### Table : TOPIC_VALUE

This table defines one value of a topic. Each topic has as many values defined as field types are defined to a category.

| Column         | Description        |
| -------------- | ------------------ |
| topic_value_id | Primary Key        |
| topic_id       | FK to TOPIC        |
| field_id       | FK to FIELD_TYPE   |
| value          | Value of the field |

### Table : ADDRESS

Store of Swiss addresses.

| Column        | Description    |
| ------------- | -------------- |
| address_id    | Primary Key    |
| region        | Name of region |
| street_name   | Street name.   |
| street_number | Street number. |
| postal_code   | Postal Code    |
| city          | City           |

### Table : DATABASECHANGELOG

Table created by liquibase containing all the migration that were done. Latest version of the table and description of the columns - [here](https://docs.liquibase.com/concepts/tracking-tables/databasechangelog-table.html)

| Column         | Description                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------ |
| id             | ID of the changeset                                                                                          |
| author         | Author of the changeset                                                                                      |
| filename       | Path to the file containing the changeset                                                                    |
| dateexecuted   | Date when the changeset was applied                                                                          |
| orderexecuted  | Order of the execution of the changeset - possible values are EXECUTED, FAILED, SKIPPED, RERAN, and MARK_RAN |
| md5sum         | Checksum of the changeset when it was executed - used for changeset change check                             |
| description    | Short auto-generated human readable description of changeset                                                 |
| comments       | Value from the changeset comment attribute                                                                   |
| tag            | Tracks which changeset correspond to tag operations                                                          |
| liquibase      | Version of Liquibase used to execute the changeset                                                           |
| contexts       | Context(s) used to execute the changeset                                                                     |
| labels         | Label(s) used to execute the changeset                                                                       |
| deployoment_id | Changesets deployed together will have the same unique identifier                                            |

### Table : DATABASECHANGELOGLOCK

This table is used by liquibase to ensure only one instance of Liquibase runs at a time. Latest version of the table and description of the columns - [here](https://docs.liquibase.com/concepts/tracking-tables/databasechangelog-table.html)

| Column      | Description                                                                     |
| ----------- | ------------------------------------------------------------------------------- |
| id          | ID of the lock - there is currently only one lock                               |
| locked      | Set to "1" if Liquibase is running against this database - otherwise set to "0" |
| lockgranted | Date and time that the lock was granted                                         |
| lockedby    | Human-readable description of who the lock was granted to                       |

# Liquibase

Liquibase is used to automate the change process of the database.
Database changes can be defined in the changelog file so a history of database changes can be kept, rolled back and liquibase will also take care of changing the local and remote database.

Liquibase Developer Workflow:

1. Use your favorite IDE or editor to create a local changeset that contains the change. Refer to the [liquibase docs](https://docs.liquibase.com/start/getting-started-liquibase-yaml-windows.html) or the existing changesets on how to do so.

   - The liquibase related files are in `marketplace-service/src/main/resources/liquibase`
   - `liquibase.properties` contains settings for the local database
   - `db.changelog-main.yml` contains the description for where liquibase should search for changelog files
   - `changelogs` folder contains files with the changesets
   - As a best practice, there should be only one change per changeSet
   - liquibase will sort the files in the `changelogs` folder by name - that's why a naming structure starting with `VX_XXX_name.yml` was used
   - A single changelog file can have multiple changesets, which are applied in the order they are in the file
   - If there is a single changeset - use for id version from the file name(for example if the file name is `V0_000_name.yml` id should be `V0_000`)
   - If there are multiple changesets - use for id version from the file name / incrementing index for the changests (for example if the file name is `V0_000_name.yml` id for first changeset should be `V0_000/1`, for second `V0_000/2`, for third `V0_000/3`)
   - guidance for version numbering and ids are not mandatory, but using same style for each change will make finding failing migrations easier

2. Run the marketplace-service to trigger the `liquibase update` command through Maven.

   - Alternatively the `liquibase update` can be run if the liquibase CLI is installed

3. Make the corresponding changes in the application code (i.e. entities, repositories etc.).
4. Test the new application code together with the database change.
5. Commit both the changeset and the application code to source control.
   - The github workflow will migrate the remote database if configured.

# Diagram of the current state of the database
![db-diagram](https://github.com/AkrosAG/Akros-Marketplace/blob/main/Architecture/images/db-diagram.png)

# Important when making database changes
In case a story makes a database change, the following should be done in this page:
1. Update tables and columns descriptions;
2. Update diagram - updating the db-diagram.png in Architecture/images/ on main branch should update the image on the page automatically;