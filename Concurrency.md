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

