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

### Table : FIELD

This table defines fields that can appear in a form.

| Column                   | Description                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| field_id                 | Primary Key                                                                                                         |
| field_type_definition_id | Determines what kind of [field](https://github.com/AkrosAG/Akros-Marketplace/wiki/Field-Type-Definitions) it is     |
| category_id              | FK to CATEGORY                                                                                                      |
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
| e-mail        | E-mail       |
| phone_number  | Phone-number |

### Table : TOPIC

This table defines the search request or the offer of an advertiser.

| Column          | Description                                                                                          |
| --------------- | ---------------------------------------------------------------------------------------------------- |
| topic_id        | Primary Key                                                                                          |
| advertiser_id   | FK to ADVERTISER (currently always set to 1)                                                         |
| category_id     | FK to CATEGORY                                                                                       |
| valid_from      | Topic is valid from.                                                                                 |
| valid_to        | Topic is valid until.                                                                                |
| search_or_offer | Indicates whether topic is a request ("SEARCH") or an offer ("OFFER"). Can only be those two values. |

`search_or_offer` should be renamed to `request_or_offer` to avoid confusion.

### Table : TOPIC_VALUE

This table defines one value of a topic. Each topic has as many values defined as field types are defined to a category.

| Column         | Description        |
| -------------- | ------------------ |
| topic_value_id | Primary Key        |
| topic_id       | FK to TOPIC        |
| category_id    | FK to CATEGORY     |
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

# Liquibase

Liquibase is used to automate the change process of the database.
Database changes can be defined in the changelog file so a history of database changes can be kept, rolled back and liquibase will also take care of changing the local and remote database.

Liquibase Developer Workflow:

1. Use your favorite IDE or editor to create a local changeset that contains the change. Refer to the [liquibase docs](https://docs.liquibase.com/start/getting-started-liquibase-yaml-windows.html) or the existing changesets on how to do so.

   - The changeLog files are in `marketplace-service/src/main/resources/liquibase`
   - The changeSet for now will happen in the `db.changelog-main.yml` file. For the future it is best practice to split changelog files by release and include them in the main.
   - As a best practice, there should be only one change per changeSet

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