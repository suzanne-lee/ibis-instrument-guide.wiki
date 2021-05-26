Regular instruments and surveys are both written in PHP.

Note: Older instruments are written with linst.

# Code Instrument/Survey in PHP

### Getting Started

1. Copy the appropriate template (found below) in your project/instruments/ directory
2. Name the file `NDB_BVL_Instrument_$TEST_NAME$.class.inc`
3. Edit the contents of the file to replace all template placeholders such TEST_NAME and $TEST_NAME$. Note that TEST_NAME within the file must match the TEST_NAME in the file name; this will also be the name of the MySQL table for this instrument.
4. Add pages (if necessary). For a single-page instrument, include all questions in main() and delete functions _page[1-9]{}. If the instrument has multiple pages, add QuickForm elements inside functions _page[1-9].

### Adding Questions

Add questions to each page using $this->addType() wrappers or use $this->createType() wrappers (in case of table/groups). Wrappers are included in [NDB_BVL_Instrument.class.inc](https://github.com/aces/IBIS/blob/21.0/libraries/NDB_BVL_Instrument.class.inc) e.g. `addTextElement()`, `addTextAreaElement()`.
* Element names must be lowercase and fewer than 64 characters (e.g. `q7_mother_maiden_name`). Never use hyphens, as it is confused with the MySQL minus sign. Element names *_status are reserved for select boxes accompanying text fields.
* For formatting questions into tables, see [Instrument Groups](https://github.com/aces/Loris/wiki/Instrument-Groups).
* For question dependencies, use [XIN Rules](https://github.com/aces/Loris/wiki/XIN-Rules).
* For extra validations, use the [instrument_validator](https://github.com/aces/IBIS/blob/21.0/libraries/instrument_validator.class.inc)
* For scoring functionality, [implement scoring](https://github.com/aces/Loris/wiki/Instrument-Scoring) through a function within the instrument class.


# Templates

### Instrument Template
The following can be used as a template for regular instruments:
```php
<?php

class NDB_BVL_Instrument_TEST_NAME extends NDB_BVL_Instrument
{
    use LegacyInstrumentTrait;

    /**
     * Sets up basic data, such as the LorisForm object, and so on.
     *
     * @param string $commentID the CommentID identifying the data to load
     * @param string $page      if a multipage form, the page to show
     *
     * @return void
     * @access public
     */
    function setup(?string $commentID = null, ?string $page = null): void
    {
        $this->formType = "XIN";
        $this->form     = new LorisForm('TEST_NAME_form');
        $this->page     = $page;

        // set the object properties
        $this->testName = "TEST_NAME"; // test_names.Test_name
        $this->table    = 'TEST_NAME'; // name of database table corresponding to instrument

        // data keyed by commentID
        $this->commentID   = $commentID;
        $config            =& NDB_Config::singleton();
        $this->dateOptions = array(
                              'language'         => 'en',
                              'format'           => 'YMd',
                              'minYear'          => $config->getSetting('startYear'),
                              'maxYear'          => $config->getSetting('endYear'),
                              'addEmptyOption'   => true,
                              'emptyOptionValue' => null,
                             );

        // setup the form
        $this->_setupForm();
    }

    /**
    * Method to build the LorisForm object into a paged form
    *
    * @return void
    * @access private
    */
    function _setupForm()
    {
        if (preg_match("/TEST_NAME(_page[0-9]+)/", $this->page, $matches)) {
            call_user_func(array($this, $matches[1]));
        } else {
            $this->_main();
        }

        //Defines the call back function for HTML Quickform to use when validating the form.
        $this->form->addFormRule(array(&$this, 'XINValidate'));
    }

    /**
    * Generates the main page of the form.
    *
    * @return void
    * @access private
    */
    function _main()
    {
        // display test name
        $this->addHeader("Instrument Title");

        // automatically adds examiner & date of administration
        $this->_addMetadataFields();

        $config      =& NDB_Config::singleton();
        $dateOptions = array(
                        'language'         => 'en',
                        'format'           => 'YMd',
                        'minYear'          => $config->getSetting('startYear'),
                        'maxYear'          => $config->getSetting('endYear'),
                        'addEmptyOption'   => true,
                        'emptyOptionValue' => null,
                       );

    }

    /**
     * Page 1
     *
     * @return void
     */
    function _page1()
    {
        // display test name
        $this->addHeader("Instrument Title");
    }

    /**
     * Page 2
     *
     * @return void
     */
    function _page2()
    {
        // display test name
        $this->addHeader("Instrument Title");
    }
}
```

## Survey Template
The following can be used as a template for surveys:
```php
<?php

class NDB_BVL_Instrument_TEST_NAME extends NDB_BVL_Instrument
{
    use LegacyInstrumentTrait;
    use instrument_validator;

    /**
     * Sets up basic data, such as the LorisForm object, and so on.
     *
     * @param string $commentID the CommentID identifying the data to load
     * @param string $page      if a multipage form, the page to show
     *
     * @return void
     * @access public
     */
    function setup(?string $commentID = null, ?string $page = null): void
    {
        $this->formType = "XIN";
        $this->form     = new LorisForm('TEST_NAME_form');
        $this->page     = $page;

        // set the object properties
        $this->testName = "TEST_NAME"; // test_names.Test_name
        $this->table    = 'TEST_NAME'; // name of database table corresponding to instrument
        // data keyed by commentID
        $this->commentID = $commentID;

        //The array of dates/timestamps to convert to database dates/timestamps
        //Any LorisForm date elements must be listed here
        $this->dateTimeFields = array("Date_taken");

        //The array of selects with multiple answers allowed
        //Any LorisForm multiple selects must be listed here
        $this->_selectMultipleElements = array();

        // required fields for data entry completion status
        $this->_requiredElements = array();

        // setup the form
        $this->_setupForm();
    }

    //If the instrument is not paged, remove the switch from the _setupForm method and add all the form Elements in this function.

    /**
    * Method to build the LorisForm object into a paged form
    *
    * @return void
    * @access private
    */
    function _setupForm()
    {
        if (preg_match("/TEST_NAME(_page[0-9]+)/", $this->page, $matches)) {
            call_user_func(array($this, $matches[1]));
        } else {
            $this->_main();
        }

        //Defines the call back function for HTML Quickform to use when validating the form.
        $this->form->addFormRule(array(&$this, 'XINValidate'));
    }

    /**
    * Generates the main page of the form.
    *
    * @return void
    * @access private
    */
    function _main()
    {
        // display test name
        $this->addHeader("Survey Title");

        $this->addBasicDate('Date_taken', 'Date of Administration', $this->dateOptions);

        $this->form->addElement(
            'select',
            'respondent',
            'What is your relationship to the child',
            array(
             ''            => '',
             'mother'      => 'Mother',
             'father'      => 'Father',
             'step_mother' => 'Step Mother',
             'step_father' => 'Step Father',
             'other'       => 'Other',
            )
        );

        $this->form->addElement('text', 'respondent_specify', 'If other, specify:');

        $this->XINRegisterRule('respondent_specify', array('respondent{@}=={@}other'), 'Required if other');

        $this->form->addFormRule(array(&$this, 'validate_main_page'));
    }

    /**
    * Generates the first page of the form.
    *
    * @return void
    */
    function _page1()
    {
        // display test name
        $this->addHeader("Survey Title");
    }

    /**
    * Generates the second page of the form.
    *
    * @return void
    */
    function _page2()
    {
        // display test name
        $this->addHeader("Survey Title");
    }

    function validate_main_page($values)
    {
         $errors = [];

        if ($values["respondent"] != "other") {
            $this->validate_empty_subquestions($values, ["respondent_specify"], $errors);
        }

         return $errors;
    }
}
```

**[PREVIOUS: Home](https://github.com/suzanne-lee/ibis-instrument-guide/wiki)**

**[NEXT: Insertion (2)](https://github.com/suzanne-lee/ibis-instrument-guide/wiki/Instrument-Insertion)**

