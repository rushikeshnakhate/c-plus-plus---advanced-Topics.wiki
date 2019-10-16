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


# Rule of five 

* copy constructor
* copy assignment operator 
* destructior
* move constructor 
* move assignment operator  

# Dynamic Memory - Heap Memory 

* allocated using new - memory allocated from Heap
* deleted using delete 
* If you got pointer using new , you have to keep track of it , i.e delete at some points
* - what if local variables ( pointer ) goes out of scope 
* - Delete too soon 
* - delete too many times
* - Never delete 


