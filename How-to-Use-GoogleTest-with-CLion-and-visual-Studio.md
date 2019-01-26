# Clion 

1.Git clone the google-test C++ test framework
From https://github.com/google/googletest.git


2.Include the google-test directories

#Add the google test subdirectory
add_subdirectory(PATH_TO_GOOGLETEST)

#include googletest/include dir
include_directories(PATH_TO_GOOGLETEST/googletest/include)

#include the googlemock/include dir
include_directories(PATH_TO_GOOGLETEST/googlemock/include)




3. Link your executable with google-test (This is after creating your executable)

#Define your executable
add_executable(EXECUTABLE_NAME ${SOURCE_FILES})

#Link with GoogleTest
target_link_libraries(EXECUTABLE_NAME gtest gtest_main)

#Link with GoogleMock
target_link_libraries(EXECUTABLE_NAME gmock gmock_main)





# Visual Studio  - Check videos here - its simple and straight forward
 boqian.weebly.com
step1-
* Compile the GoogleTest Libs after downloading from GitHub as below 
 * crate a new project in visual studio and add gmock_main.cc , gmock_all.cc gtest_all.cc , gtest_main.cc
 * Left Click on Project -> Properties -> c/C++ -> Precompiled Headers - say No and save it
 * Left Click on Project -> Properties -> c/C++ -> General -> Additional Include directories -> set two path as below  for gtest and two for gmock

* * C:\Users\UserName\Downloads\googletest-master\googletest-master\googletest
* * C:\Users\UserName\Downloads\googletest-master\googletest-master\googletest\include

* * C:\Users\UserName\Downloads\googletest-master\googletest-master\googlemock
* * C:\Users\UserName\Downloads\googletest-master\googletest-master\googlemock\include


 * select project - properties - General - Configuration Type - Static Library - Build it 
 * Now Build the GoogleTest Library 

* Now Create a New Project 
 * in New project Remove Use PreCompiled Header Options 
  * Link Newly compiled GoogtestLibs and Use it .


# Google Test Details 
* parameterized test 
* Report generation 
* Different Options of Assertion 


Real World Unit Testing issue 
 Dependencies - which takes lots of time and we cannot use them while Unit testing , So we need to use Google-Mock to remove dependencies 
Why to Use Google Mock 
* Remove Dependencies 
* Reduce Run Time 
* I can create good test coverage since we can control fake objects ( dependencies ) 




**TestCase Name** 
* first parameter should be valid test case name 
* Test case name should be clear to understand 
* use DISABLE_ prefix to disable the test case 


### **Command Line Arguments **

gtest --help 

**_Test Selections commands  _**

  --gtest_filter 
          xyztest
          xyztest*
          *xy*
    Run all the test starting with xyz.* startingwith abc* except xyz.old , Please note separated by :
          zyz.*:abc.*:-xyz.old 


  --gtest_also_run_disabled_tests



**__Test Execution  commands__**

--gtest_repeat=count - We can run same case multiple time 
--gtest_shuffle 
--gtest_random_seed=number



**_Test Output Commands_**

--gtest_colir - On/OFF/Auto
--gtest_print_time 
--gtest_output=xml


--gtest_break_on_failure - DO not use in CI server 
and many more.....




## Three parts of Unit Test - called AAA

Unit test should be divided as 
* Arrange - Set Up Pre-Condition, Dependencies and input . It also initialize fake Objects and set up its behavior .
* Act - Invoke the  method - Usually Single line of action exa play Button to start test 
* Assert  - Verify the result 







## Assert - 
* Multiple macros for checks 
* Generally at the end of test 
* ideally one per test 

ASSERT - Fatal Failure abort current function 
EXPECT - non-fatal Failures - Does not abort current function 




## String Assertion 

Generally EXPECT_EQ/ASSERT_EQ works fine but for char style we need to use below assert
ASSERT_STREQ( str1, str2);
EXPECT_STREQ( str1, str2);


ASSERT_STRNE ( str1, str2);
EXPECT_STRNE ( str1, str2);

ASSERT_STRCASENE ( str1, str2);
EXPECT_STRCASENE ( str1, str2);



## Exception Assertion 

for specific exception 

ASSERT_THROW ( statement , Exception_Type);
EXPECT_THROW ( statement , Exception_Type);

for any exception 

EXPECT_ANY_THROW ( statement ) ;
ASSERT_ANY_THROW ( statement ) ;


to confirm no exception thrown

EXPECT_NO_THROW ( statement ) ;
ASSERT_NO_THROW ( statement ) ;




## Predicate Assertion 

it has method which can retrun true and false and which can return some values 

ASSERT_PRED1( IsEvenNumber,num);

EXPECT_PRED1( IsEvenNumber,num);


ASSERT_PRED2( IsMutuallyPrime,a,b);

EXPECT_PRED2( IsMutuallyPrime,a,b);






## Adding Custom Message 

ASSERT_EQ(x,y) <<" this is test to compare";



## Creating Text Fixture - To reduce the code - Duplication 


class MyFixTure : public ::testing::Test {

virtual void SetUp() { //common COde Here }

virtual void TearDown () {//common code Here }

};

TEST_F( MyFixTure , This_IS_TEST )  {

//Test Case Data 

};







## Using Parameterized Test  - it has three steps as below 




* Define Fixture 
class MyFixture : public :: testing::TestWithParam<int> {

};


* Instead of Using TEST use TEST_P
TEST_P(MyFixture ,TestCaseBName) {
Foo fooObj;
EXPECT_TRUE( fooObj.Method(getParam() );
}


* Instantiate test case 
InSTANTIATE_TEST_CASE_P ( InstantiationName,MyFixtute,::testing::values(1,2,3,4));


