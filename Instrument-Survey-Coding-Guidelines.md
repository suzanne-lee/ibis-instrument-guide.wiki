## Naming Convention
* **Regular Instrument**: 

    `NDB_BVL_Instrument_[TEST_NAME].class.inc`

* **Survey**: 

    `NDB_BVL_Instrument_[TEST_NAME]_survey.class.inc`


## What to include in _main()
* **Regular Instrument**: 

    * Must include `$this->_addMetadataFields();` which adds the following fields: examiner, date of administration, candidate age, window difference

* **Survey**: 

    * Must include `Date_taken` and `respondent` fields 
    * Do not include examiner field to surveys