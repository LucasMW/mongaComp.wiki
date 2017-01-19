# Calling C Functions

Monga can use C functions. 

These functions must be declared in monga, and defined in C.

Standard C functions can be used by simply be declared:

    int exit(int number); //will render C exit usable

You can also use your own C functions, for example

    char[] readFile(char[] filename); // monga source
   
    //(...)
    char[] fileStr;
    fileStr = readFile("input.txt");

In C this function its something like this
 
    char * readFile(char* path)
    {
	int size;
	FILE * input;
	char * fileString;
        //(...) 
        return fileString;
    }

However for C functions to be used in monga, these functions must be able to be declared in monga

some notable examples that can't be used are printf() and scanf() due to their elipse

anything with void* can't, also.

Note that you will need clang to compile C functions to LLVM to use this feature, since MongaComp isn't a C compiler.

    
    