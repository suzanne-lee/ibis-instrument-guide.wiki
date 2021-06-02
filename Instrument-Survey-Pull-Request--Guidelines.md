# What to include in your PR

## Creating a New Instrument/Survey

If you are making a pull request for a new instrument/survey, your PR must include the following files:
* The instrument file 
    * `instruments/NDB_BVL_Instrument_[TEST_NAME].class.inc` or `instruments/NDB_BVL_Instrument_[TEST_NAME]_survey.class.inc`
* The CREATE TABLE file
    * `tables_sql/[TEST_NAME].sql`
* The meta file 
    * `tables_sql/[TEST_NAME]_Meta.sql`

## Updating an Existing Instrument/Survey 

If you are making a pull request with modifications to an existing instrument/survey, your PR must include:
* The instrument file 
    * `instruments/NDB_BVL_Instrument_[TEST_NAME].class.inc` or `instruments/NDB_BVL_Instrument_[TEST_NAME]_survey.class.inc`

If you are making minor changes that do not affect the database, such as fixing typos or changing the header on the front-end, you do not need to include any additional files. 

If you are adding new columns or changing existing columns, you must include:
* An SQL patch with the appropriate ALTER TABLE queries
    * `tables_sql/yyyy-mm-dd_Redmine_[Ticket Number].sql`
* The CREATE TABLE file with modifications that reflect the changes  
    * `tables_sql/[TEST_NAME].sql`

If you are changing existing data in any of the database tables, you must include:
* An SQL patch with the appropriate UPDATE queries
    * `tables_sql/yyyy-mm-dd_Redmine_[Ticket Number].sql`

If you are adding new data to the database, such as adding instruments/surveys to subprojects or visit labels, you must include:
* An SQL patch with the appropriate INSERT queries
    * `tables_sql/yyyy-mm-dd_Redmine_[Ticket Number].sql`
