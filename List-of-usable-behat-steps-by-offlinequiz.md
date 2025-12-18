# Introduction
This list is for behat developers who want to help developing new behat steps. This is the list of all behat steps that are written in offlinequiz.
## Differences between "Given", "When" and "Then" Steps
### Given steps
Given steps are used before the test. These steps don't click through the UI, but just directly write into the database. Given steps in Offlinequiz are always written in passive, when not extended by moodle core. Do not use these for testing, they are just for providing a prepared environment where you can test the plugin afterwards. Usually you use these steps in the "background" phase
### When steps
When steps are used to click through the web pages. You should use these to make your test more understandable than using xpath and css selectors. Also some steps use multiple clicks to improve readability.
### Then steps
Then steps are used to test if the result is correct.

## offlinequiz core
### Given steps
*     And the following "mod_offlinequiz > offlinequizzes" exist:
      | name            | course | fileformat |
      | testofflinequiz | C1     | LATEX       |
    Extends the official core step. The following fields are usable:
    * pdfintro
    * introformat
    * timeopen
    * timeclose
    * time
    * grade
    * numgroups
    * decimalpoints
    * questionsperpage
    * docscreated
    * shufflequestions
    * shuffleanswers
    * printstudycodefield
    * papergray
    * fontsize
    * fileformat
    * showquestioninfo
    * showgrades
    * showtutorial
    * iddigits
    * disableimgnewlines
    * algorithmversion
    * experimentalevaluation
    * participantsusage
    * pdffont
*     The following questions are added to the offlinequiz "testofflinequiz"
      | questioncategory  | questionname     | group | maxmark |
      | Test questions    | Multi-choice-001 | A     | 1       |
  Adds questions to the database with SQL
### When Steps
*     I duplicate the following activities:
      | name        |
      | duplicate 1 |
      | duplicate 2 |
  Duplicates the named activites all at once with the bulk action option
## offlinequiz correct
### When Steps
*     I click on the edit icon number 3 in the upload number 2
  On the uploaded files page clicks on the edit icon in a certain upload. If you upload a zip file there are multiple sub-files, so you have to provide the exact number here too
## offlinequiz_overview
### When Steps
*     I "Show all results" in the offlinequiz result overview of the offlinequiz "testofflinequiz"
  Goes to the overview report page of the given offlinequiz and uses the select to display the given version of the report
### Then steps
*     I should see "This is a test" 16 times
  Tests if there is a text a certain amount of times. 
## offlinequiz_rimport
### when steps
*     I upload the file "/mod/../import_multipage_incomplete.zip" to the offlinequiz "testofflinequiz" and let it evaluate
  Uploads the given file to the offlinequiz and runs the cron so long until no further adhoc task is there