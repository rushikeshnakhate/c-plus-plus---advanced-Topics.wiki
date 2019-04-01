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



## Test configuration files

The test configuration files apart from the actual test files and folders are:
Suite initialization files
A folder in the Robot Framework denotes a test suite for all the files and subfolders contained in it. As there is no way to specify metadata of the test suite except for the folder name, there is a provision for special files that pertain to the folder in which they are placed. As with specifying a directory as a module in Python, initialization files have to be named as __init__ and their extension can be any valid extensions allowed by the Robot Framework. The format of these files is the same as test case files, but apart from few exceptions, the test case options are not allowed.

The configuration specified here overlaps with the allowable configuration in test case files as well in case of defining tags, setup, and teardown actions as well as test case timeouts. However, the changes overridden in these files are applicable to the entire test suite in which this initialization file exists.

One setting that deserves a considerable mention is the presence of suite setup and teardown. These only get executed once before and after the execution of all the tests present in the given test suite as well as in any sub-test suites as well. Also, if there are any sub test suites within the test suite, then the initialization files of these will be run likewise too. An example for this could be as follows:

| Setting | Value | Value |

| Documentation | suite init file |

| Suite Setup | Log | This is the setup method for the entire suite |

| Force Tags | example |

| Suite Teardown | Log | This suite has ended |


## External variable files
The variables are defined as ${Variable Name} for normal, single-valued variables and as @{Variable Name} for a variable containing a list of different values.

## STRUCTURE

A variable file can typically store a large amount and type of variables. For example a variable file can have the following structure that declares various types of variables:

`*** Variables *** `

`${Weather}  London  Cloudy  25 `

`${humidity}  75 `

`${MARKS}  65.5 `

`@{DAYS}  Monday  Wednesday  Friday  Sunday`


## PYTHON/JAVA FILES CONTAINING VARIABLES
The variables can also be created in a Python or a Java file as in certain cases a Python or a Java class might need to save some dynamic data value at runtime, which can be passed to the tests in need. Only restrictive thing is that the python class name should be the same as its module and the Java class must not be in any kind of package.

The easiest way to do this is to place the Python/ Java source in the same location as the test file itself (but is not recommended if you are having a separate application or a large number of tests/scripts). 

If you need to refer some value from external service or application, then the source file used can be referred to populate its variables which can be used in the tests.

For instance, a hash can be set/modified as variable in the Python file as:
_person = { 'name' : 'John Doe','age' : '26', 'grade' : 'A', 'gpa' : 8.9 }_

And in a Java file it can be modified as:
_public String name = "Robot Framework";_



Also, it can be used in the tests as:
`*** Setting ***`

`Variables  python_file.py`

`Variables  JavaFile.java`

`....`

`*** Test Cases ***`

`...`

  `Log  For ${person['name']}, the grade obtained was ${person['grade']}`

  `Log  You are using ${name}`


Just as with any other variable defined in the test itself the variables specified in these programs can be used.

In a similar manner, there is a provision for getting variables from a special function in the Python/Java code as get_variables/getVariables. The variables have to be prefixed with LIST keyword failing, which they will be assumed as scalars and can only have a single value.

TIP
_The variables as well as function setting these variable are visible to the Robot Framework tests if they have default or higher scope in the classes._

_While the variable defined in Java is usable only with Jython runtime, one can use the Python file in any Robot Framework runtime, as all runtimes basically descend from Python._



To use the variables present in a resource file into a test case, variables keyword followed by the absolute or relative path to the variable file (the .class or .py as the case may be) can be given. And the variables defined in the variable file can be used as they were defined in the variables table within the file itself like the following:

`*** Setting ***`

`Variables  path/to/variablefile.py`

`Variables path/to/java_file.class`




## Resource files
Resource files are necessity when there is need to save the variable data as well as higher level user keywords. The term user keyword will be explained in this book later on, but it is suffice to say that a user keyword is basically a keyword that is not present in any library but in the same file or an external resource file.

### STRUCTURE

The resource file cannot have test cases. Apart from this, it is the same as the test case file. In the actual test case file, this file will have to be imported by the name of Resource under the settings table. After specifying the resource, the file path has to be submitted, which can be absolute or relative to the test case in question.

As mentioned, the resource files specify the variables and custom user keywords, so it contain the tables for the variable definition and keyword definition along with the settings table that can allow for import of some external library as the user keywords might be there to act as an alias for some external library. An example of resource file can be as follows:


`*** Settings ***`

`Resource  Path/to/another_resource`


`*** Variable ***`

`${USER}  Test user`


`*** Keyword ***`

`Print welcome message for  [Arguments]  ${USER}`

    `Log  Welcome ${USER}!`



The creation of keywords adds to the available syntax in the tests and inside the test file, this can easily be used.




`*** Settings ***`

`Resource  path/to/resource_file.txt`


`*** Test Cases ***`

`Test user defined keyword loaded from resource file`

  `Print welcome message for  Mister President`











## Test setup and teardown
During testing, there is a need for performing certain tasks that have to be carried out at specific times during the execution of the tests. These operations are typically carried out before and after the tests. These are known as test setup and teardown (often known as pre-conditions and post-condition) and are present universally across different structured tests, such as unit, functional, and even acceptance testing.

A test setup occurs before the beginning of a test and a test teardown occurs after the execution of a test. It is worth mentioning that a test teardown runs after the test irrespective of whether it is a success or a failure. The only condition when it will not execute is the unconditional termination of the test, which occurs during a test error. These portions of test contain pre-conditions needed for tests such as opening of the web browser to a particular page, setting up a database connection and so on. And when the test gets completed, closing the opened connections, browsers, or resources and ensuring any further operation do not carry any repercussions of the actions undertaken during the tests.

Role of setup/teardown in automated testing are as follows:

* Setup Test Environment
* Create test environment
* Load initial test data
* Repeat for each test
* Set up individual test requirements
* Perform operations and assert conditions
* Clean up resources used for test
* Summarize/save useful information
* Restore environment state to its initial condition
* Analysis of the test execution


The setup and teardown operations can be applied to both test as well as test suite level. It is not applicable within the tests. If there is a need to insert it between different statements in the tests, there are chances that the tests are not written correctly and the test structure needs to be relooked and refactored into smaller tests and parameterized according to the requirements pertain to stories for individual tests.

Being a robust framework in itself, the Robot Framework offers the capabilities of using these operations under both test suites as well as individual tests. For test suite, one can use the initialization file and for individual tests. The settings table in the test file itself can be utilized that can contain test setup and test teardown settings or even inside the test case itself in form of setup and teardown action. Using None after specifying a condition signifies that particular operation is not possible. A brief overview of some feature is provided as follows:

`*** Settings ***`

`Test Setup  Open database connection`

`.....`

`*** Test Case ***`

`Some test case  [teardown]  Close connection`


`Case without teardown  [teardown]  NONE`


`Alternative names  [Precondition]  some conditions`

    `[Postcondition]  Cleanup this mess`



The test setup and teardown thus offer a way for us to take the repetitive portions of tests at a single place and do not repeat same set of instructions all over the place, thus setting up scene for test automation and re-use through test parameterization.