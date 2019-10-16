# Static Memory 

* its handled by compiler 
* when we build programme whole chunk of memory is being allocated , large enough to store all static and global variables .
* This also included string in programme , which are included in area of static memory known as string table 



# Stack Memory 

* Every time function is called compiler allocates memory for parameters and local variables for function being called 
* stack space for main is simple . 
1. Single storage  space for local variables .``
1. these stack spaces for local function is called stacks frame ``
1. when the function is called from main new stack frames are created on the top of existing frame for main function .




# Dynamic Memory - Heap Memory 

* allocated using new - memory allocated from Heap
* deleted using delete 
* If you got pointer using new , you have to keep track of it , i.e delete at some points
* - what if local variables ( pointer ) goes out of scope 
* - Delete too soon 
* - delete too many times
* - Never delete 


# Rule of five 

* copy constructor
* copy assignment operator 
* destructior
* move constructor 
* move assignment operator  


# Tips for easy Memory Managment 

* Imagine a template class with just one member variable  
* construtor saves the T* in member variable , Meaning we do new in contructor and assign it to member variable .
* Destructor will delete that T* , which means we are good no memory leak at all .

But this is not true if we copy or assign we need to decide what to do with it , so have to use move and copy contructior. 
of if we do not want to get copy we use to make copy contructor private in old days now we can mark constructor as deleted which prevent the code using it .

We could also use deep copy ,we could also implement shallow copy and then keep a count and based on count call detructor to delete , this is what is being achieved in modern c++ with smart pointers .


smart pointers are automatically initialized to nullptr 
* unique_ptr - low overhead - only thing is cannot copy but we can use std::move 







* shared_ptr - this can be shared and it keep the count when count is zero last destructor delete memory 
Example for shared_ptr

 class Resource{};

 class Person {
   Resource *ptr ;

   ~Person() ;
 };

 ~Person::Person() {

  delete ptr ;

  ptr= new Resource ();

 }


======================With smart Pointer========

 class Resource{};

 class Person {

 std::shared_ptr <Resource> ptr ;

   ~Person() ;
 };

 ~Person::Person() {

  ptr.reset ()

  ptr = std::make_shared<Resource>() ;

 }


so when ptr is copied or passed to function counter is increased automatically and decremented when goes out of scope . 
 




* weak_ptr 