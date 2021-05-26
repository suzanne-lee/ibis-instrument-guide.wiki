**[PREVIOUS: Instrument Insertion (2)](https://github.com/suzanne-lee/ibis-instrument-guide/wiki/Instrument-Insertion)**

# Testing an Instrument

### Find the instrument 

The `php assign_missing_instruments.php confirm` from the previous page should have populated the appropriate candidates with the instrument.

1. Using the filters in the Access Profile/Candidate List module, find a DCC candidate of the correct subproject and that has the correct visit label/timepoint.
2. Go to that candidate's test battery and click the instrument you have inserted. 
3. You can now enter sample data, testing each field's type and logic constraints.

# Testing a Survey

### Create a survey

1. Using the filters in the Access Profile/Candidate List module, find a DCC candidate of the correct subproject and that has the correct visit label/timepoint.
2. Navigate to the Survey Module and click the Add Survey button.
3. Input the IDs of the candidate, select the correct Survey and timepoint, and create the survey. 
4. You can now find the survey in the list using the filters.
5. Click the URL of the survey you have created.
6. You can now enter sample data, testing each field's type and logic constraints.


# Finalizing 

Before creating a pull request, do the following:
* Run phpcs & phpcbf on the instrument 
* Ensure the instrument loads on the front-end within the proper visit label and cohorts
* Ensure data entry, XIN Rules, and other instrument validations are enforced by the instrument

When creating a new instrument/survey, ensure you have the following 3 files included in your pull request:
1. NDB_BVL_Instrument_$TEST_NAME$.class.inc
2. $TEST_NAME$_Meta.sql
3. $TEST_NAME$.sql

Finally, you can create a pull request to the IBIS repository :)



 