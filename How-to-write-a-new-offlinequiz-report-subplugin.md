# General information

Offlinequiz is seperated into multiple smaller subplugins each just doing some part of the work for the plugin. While this wasn't the intended way of programming when the plugin was released, it got more and more seperated into smaller subplugins. With the recent (5.0) inclusion of identified subplugin we started implementing some hooks that you can provide to improve offlinequiz without needing to change the offlinequiz core. If you have any suggestions for additional hooks feel free to contact us via github, we are happy to help.


# List of official offlinequiz subplugins
At the moment there are the following subplugins:
1. **rimport**: Responsible for uploading and evaluating the scanned pages as well as scanned pages for students.
2. **overview**: Responsible for displaying the results of the tests
3. **correct**: anything that has to do with changing results after the evaluation is done in this subplugin.
4. **statistics**: Calculating and displaying the statistics of the test after the first evaluation
5. **identified**: For printing answer forms with prefilled idnumber crosses

## Writing your own offlinequiz subplugin
For offlinequiz to work you have to do the following things:
* create an folder /report/$yourplugin subfolder with the version.php and a lang-file, like in any other moodle plugin
* create the /report/$yourplugin/classes folder and create the report.php file.
  * This file needs to have a class called report which extends the mod_offlinequiz/default_report class
  * you have to provide the public function display($offlinequiz, $cm, $course) which echos the output of your plugin
  * you have to provide the function add_to_navigation(navigation_node $navigation, $cm, $offlinequiz): navigation_node, which adds your navigation nodes.
  * you have to provide the report title with the function get_report_title() which is displayed at the top of your page
  * you have to implement the function get_navigation_key which just offers a key for your plugin to see which tab is used in the navigation
  * you may implement the function route($offlinequiz, $cm, $course, $tab): string|false, which provides the option to redirect the user depending on request variables
