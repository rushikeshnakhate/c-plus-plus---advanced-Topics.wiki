Create a folder named simpleapp, this will serve as the application root folder.
Inside this, create a folder named testsuites, this will contain all the test configuration files.
Within the testsuites folder create a file, Test_Case_1.txt, with the following contents:


" *** Test Cases *** "

"First Test Action  log  this is a basic test"

_NOTE_
_Note that there are two spaces before and after the log keyword._


Now run the project by calling Pybot script and passing the testsuites folder as an argument. You should get something similar to the following screenshot:






This confirms that the project has run successfully. You can view the results and log from generated HTML pages and perform future calculations over the data by using the XML file.











## Test naming conventions
Test naming conventions are important for the standardization and coherence of the tests. It also indicative of the quality of tests as the naming and placement of tests; and the use case scenarios indicate their order and relevance, which can be very useful when the tests are maintained in future.


## Creating an execution order
In order to name tests, the Robot Framework is very peculiar; it uses the configuration file and folder names to determine the execution order and test naming.

For example, consider the following arrangement of different test files and folders in the test project in the file system:

application/

tests/

Test1.txt

Other tests/

Another test.txt



Running the pybot in the application folder will result in creation of different testsuites in the report based on the order of their presence in the file system. The following screenshot shows the file structure of a Robot Framework test:

![https://github.com/rushikeshnakhate/c-plus-plus---advanced-Topics/blob/master/3033OS_02_01.jpg](https://github.com/rushikeshnakhate/c-plus-plus---advanced-Topics/blob/master/3033OS_02_01.jpg)

After running, the tree command lists out the file/folder hierarchy. Here, the Robot Framework will infer the test hierarchy, group the tests, and nest test suites in form of files and folders. From this example, you can observe the following:

. The testsuites folder will be the root test suite.

. The folders such as 1__first_test beneath the testsuites folder will act as nested test suites.

. The test files contained within these folders will be the further nested test suites.


Test suite hierarchy is detailed in the log file. In order to organize the results, it is important to ensure proper naming. So, instead of using spaces, underscore "_" should be used (as demonstrated in the preceding example).
In order to get proper ordering irrespective of the test names, prefixing the test configuration with numbers can be done.

For example, tests contained in
 testsuites/2__different_file_formats/2__a_tsv_file_test.txt will be nested, which can better be explained from the following screenshot:

![https://github.com/rushikeshnakhate/c-plus-plus---advanced-Topics/blob/master/logs.jpg](https://github.com/rushikeshnakhate/c-plus-plus---advanced-Topics/blob/master/logs.jpg)











## TEST RANDOMIZATION
Sometimes, there may be requirement to explicitly disregard the execution order and run tests in random order. In that case, you can use the randomize option in the pybot command. This has the following options:

To randomize all the test suites as well as the tests contained within them:
pybot --randomize All all_tests
To randomize suites without affecting the tests contained within the lowest level suite:
pybot --randomize suites all_tests
To randomize only the tests within the suites, the suite execution order is unchanged:
pybot --randomize tests all_tests
To remove any randomization, if set in the command line:
pybot --randomize none all_tests



In case of applying proper naming conventions like the following example, the example's test hierarchy will result in more understandable tests and the execution order of the tests can be easily predetermined. You can now easily infer the order of execution and hierarchy that will be present in the following order:

application/

testsuites/

1__Software_initialization.txt

2__main_screen_checks.txt

3__test_aux_controls/

1__check_user_details.txt

2__check_aux_control.txt

4__check_values/

1__primary_values.txt

2__footer.txt

3__links_to_other_controls.txt

....

It is noteworthy that the only exception to this naming rule is in form of initialization files, which are named as __init__ followed by the extension as used in other test files. As there is only one init file per folder, it is clear that such a file contains information about its folder and the information contained in it pertains to the test suite itself.


## Test file structure

So far, it has been demonstrated that whitespaces play an important role in configuration files. The test configuration is written in a tabular format with each column having separate elements such as test element. The Robot Framework allows flexibility in specifying the separations among the different columns in a test file as well as supporting different formats for the test files, which you can choose at your discretion. Note that depending upon the file extension; a suitable parser is selected during runtime. Some of the supported formats are as follows:

* HTML
* TSV
* Plaintext
* Piped text
* RestructuredText


Example for HTML format 
`<table>`
  `<th>Test Case</th>`
  `<th>Action</th>`
  `<th>Argument</th>`
  `<th>Argument</th>`
  `<tr>`
    `<td>First Test Action</td>`
    `<td>Log</td>`
    `<td>This is a test written in HTML</td>`
  `</tr>`
`</table>`

