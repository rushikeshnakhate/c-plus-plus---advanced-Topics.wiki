
# Array 
* memory is stored in contiguous location 
* STL Array - benefit - STL iterator and algorithm can be used 





#  Problem :Storing Fixed Size of Object with Range based Loop 

	const uint32_t numberOfElement{ 5 };
 	int32_t nArray[numberOfElement]{ 1,2,3,4,5};
 	for (auto && n : nArray) {
 		std::cout << n << std::endl;
 	}
 	


# Using STL Array 

 #include<array>

*  int main() {
*  	const uint32_t numberOfElement{ 5 };
*  	std::array<uint32_t, numberOfElement>nArray{ 1, 2, 3, 4, 5 };
*  	for (auto && n : nArray) {
*  		std::cout << n << std::endl;
*  	}
*  	return 0;
*  }





# when capacity of array is exhausted and new element is added it increase the capacity by 50%

1. #include<vector>
1. int main() {
1. 	std::vector<uint32_t> myVector{ 1,2,3,4 ,5,6,7,8,9,10};
1. 	std::cout << myVector.capacity() << std::endl;
1. 	std::cout << myVector.size() << std::endl;

1. 	myVector.emplace_back(14); 
1. 	std::cout << myVector.capacity() << std::endl;
1. 	std::cout << myVector.size() << std::endl;

1. 	return 0;
1. }


O/p 
10 
10 
15 
11



# Adding element at any arbitrary point 

