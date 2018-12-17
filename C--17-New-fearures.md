# Nested name Space Syntax

namespace company::dept::section {
    int x=1l;
}




# New Rule for Auto-detection from braced initialize list
#include <iostream>

template <typename  T1, typename T2 >
class Test {
private:
    T1 t1;
    T2 t2 ;
public:
    Test ( T1 t1 , T2 t2) {}
    void getSize() const {
        
        std::cout<< this->t1<<":"<< sizeof(t2) <<std::endl ;
    }
};

int main() {
         Test < int , int > obj1(10,10) ;
         obj1.getSize() ;

***
         This is new Syntax in C++17
         Test obj2("name","surname");
***

         obj2.getSize() ;
          return 0;


}



# simplified static assert - Need to study this in Detail



# #invoke method can be used to call functions  , function pointers , member pointer  - Need to check usage for this feature.

invoke ( & MyClas::memberfuction , Object , param)






