# Get the Number of CPU On the system - Please include iostream and thread - not visible on WIKI page 

#include-iostream

#include--thread




int main(int argc , char **argv ){

 	const unsigned int numberOfCore{ std::thread::hardware_concurrency() };
 	std::cout << numberOfCore << std::endl;
          return 0;
 }





# Basic thread Programme





#include<thread>
 void threadtask() {
 	for (unsigned int i = 0; i < 20; i++) {
 		std::cout << "this is outPut from thread" << std::endl;
 	}
 }


int main(int argc , char **argv )
{

	const unsigned int numberThread{ std::thread::hardware_concurrency() };
	if (numberThread > 1) {
		std::thread myThred{ threadtask };
		myThred.join();
	}
	
	//::testing::InitGoogleTest(&argc, argv);
	//return RUN_ALL_TESTS();
	return 0;
}




# How To Initialize class member Variable 

## Method -1 
* class Test {
* int int_var_1;
* float float_var_2;
* public:
*        Test();
* };
* In cpp would be:
* Test::Test() : int_var_1(100), float_var_2(1.5f) {}

## Method-2
* class  Test  {
  unsigned int MAX_OBJECT = 4;
* };



* You should use the first method when you are initializing non-static const variables (at the constructor). 
* That is the only way you can modify those kinds of member variables (unless you are using C++11).
* Static member variables can be initialized by using proper scope resolution operators (outside the class)
* Method 2 C++11 started supporting


