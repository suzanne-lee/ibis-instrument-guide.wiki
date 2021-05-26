**[PREVIOUS: Create an instrument/survey (1)](https://github.com/suzanne-lee/ibis-instrument-guide/wiki/Create-an-Instrument-or-Survey)**

# Creating and Populating Meta File
1. In the project/tables_sql folder, create a file called $TEST_NAME$_Meta.sql. This file will be included in your pull request.

2. For both regular instruments and surveys, include INSERT statements for the test_names table and instrument_subtests table, as follows:

### Insert into test_names table 

```mysql
-- If the test is a regular instrument, set isDirectEntry = 0
-- If the test is a survey, set isDirectEntry = 1
INSERT INTO test_names (Test_name, Full_name, Sub_Group, isDirectEntry) VALUES ('TEST_NAME', "Instrument/Survey Title", 1, 0);
```

### Insert into instrument_subtests table 

```mysql
-- The number of instrument_subtests statements corresponds to the number of pages in the test
-- If the instrument only has a main page, do not include any instrument_subtests statements 
INSERT INTO instrument_subtests (Test_name, Subtest_name, Description, Order_number) VALUES ('TEST_NAME','TEST_NAME_page1', "Page 1", 1);
INSERT INTO instrument_subtests (Test_name, Subtest_name, Description, Order_number) VALUES ('TEST_NAME','TEST_NAME_page2', "Page 2", 2);
```

3. For ONLY regular instruments, include INSERT statements for the test_battery table, as follows:

### Insert into test_battery table 

```mysql
-- The number of test_battery statements corresponds to how many subprojects and visits are associated with the instrument
INSERT INTO test_battery (Test_name, AgeMinDays, AgeMaxDays, Active, Stage, SubprojectID, Visit_label, CenterID) VALUES ('TEST_NAME', '0', '0', 'Y', 'Visit', '$subproject_id$', '$visit_label$', NULL);
```

4. For ONLY surveys, include INSERT statements for the survey_test_battery table, as follows:

### Insert into survey_test_battery table 

```mysql
-- The number of survey_test_battery statements corresponds to how many subprojects and visits are associated with the survey
INSERT INTO survey_test_battery (Test_name, Active, SubprojectID, Visit_label) VALUES ('TEST_NAME', DEFAULT, $subproject_id$, '$visit_label$');
```

Example for [Meta file for regular instrument (ABCL)](https://github.com/aces/IBIS/blob/21.0/tables_sql/ABCL_Meta.sql).

Example for [Meta file for survey (SCAARED_ADULT)](https://github.com/aces/IBIS/blob/21.0/tables_sql/SCAARED_Adult_Meta.sql).


# Instrument Insertion 

1. Run the SQL statements in your Meta file
2. Run the following commands in the loris/tools folder (NOT the project folder)

### Create Instrument Table

`cd /var/www/loris/tools`

`ls ../project/instruments/NDB_BVL_Instrument_$TEST_NAME$.class.inc | php lorisform_parser.php`

`cat ip_output.txt | php generate_tables_sql.php`

There will be a file called $TEST_NAME$.sql in the project/tables_sql directory with the CREATE table statement.

For surveys, manually add the following two lines to $TEST_NAME$.sql, below the Date_taken line:

```sql
`Candidate_Age` varchar(255) default NULL,
`Window_Difference` varchar(255) default NULL,
```

### Source Instrument Table 

3. Source the table created in step #6, either on your GUI or from your MySQL console by running the following commands:

`DROP TABLE IF EXISTS $TEST_NAME$;`

`source /var/www/loris/project/tables_sql/$TEST_NAME$.sql;`

### Clean Flag Table

`DELETE FROM flag WHERE Test_name="$TEST_NAME$";`

# Populating the Battery

4. For regular instruments: run the following commands in the loris/tools folder (NOT the project folder):

`php assign_missing_instruments.php`

`php assign_missing_instruments.php confirm`

5. For surveys: since surveys are created manually on the front-end through the survey module, you do not need to run any additional commands. 

**[NEXT: Testing, Troubleshooting, Finalizing (3)](https://github.com/suzanne-lee/ibis-instrument-guide/wiki/Testing-&-Finalizing)**


