Create a folder named simpleapp, this will serve as the application root folder.
Inside this, create a folder named testsuites, this will contain all the test configuration files.
Within the testsuites folder create a file, Test_Case_1.txt, with the following contents:


" *** Test Cases *** "

"First Test Action  log  this is a basic test"

_NOTE_
_Note that there are two spaces before and after the log keyword._


Now run the project by calling Pybot script and passing the testsuites folder as an argument. You should get something similar to the following screenshot:
[         c-plus-plus---advanced-Topics/3033OS_02_01.jpg       ](         c-plus-plus---advanced-Topics/3033OS_02_01.jpg       )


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
[https://github.com/rushikeshnakhate/c-plus-plus---advanced-Topics.git/3033OS_02_01.jpg](https://github.com/rushikeshnakhate/c-plus-plus---advanced-Topics.git/3033OS_02_01.jpg)


