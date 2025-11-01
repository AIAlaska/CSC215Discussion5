# CSC215Discussion5

1. What is Memory used for in a computer and in C++?
Memory is used to store data and instructions that a CPU and program use to execute. In C++, memory holds variables, objects, functions, and temporary data for the program when it runs. 
________________________________________
2. What is a memory address? Use an analogy to explain this.
A memory address is where the data is stored—like a house number. If data is a person, the memory address is their home address so the CPU knows exactly where to find them.
________________________________________
3. What are the two largest types of memory in C++?
•	Stack Memory: For local variables and function calls, managed automatically.
•	Heap Memory: For dynamically allocated data, managed manually.
________________________________________
4. What is Stack Memory in C++?
Stack memory is a fast, automatically managed region of RAM used to store local variables, function parameters, and return addresses. It works in a Last-In, First-Out manner and is limited in size compared to the heap, similar to how some databases store data. 
________________________________________
5. What is a Stack Frame in C++?
A stack frame is a block of memory created each time a function is called. It holds local variables, parameters, and return addresses for that call and is destroyed when the function exits.
________________________________________
6. How Large is Stack Memory in C++?
Stack memory usually ranges from 1 MB (Windows) to 8 MB (Linux/Mac) per thread depending on the OS and compiler. It’s much smaller than heap memory, and exceeding the limit causes a stack overflow error.
________________________________________
7. Explain how the Stack Memory works in C++.
When a function is called, a new frame is added to the stack for its local data. When that function finishes, its frame is removed, cleaning up all associated memory automatically. 
________________________________________
8. Give a small code example of Stack memory in action (more than one function):
cpp
#include <iostream>
using namespace std;

// Function: Adds two numbers and prints their sum
void addNumbers(int a, int b) {
    int sum = a + b; // Local variable on the stack
    cout << "[addNumbers] Sum: " << sum << endl;
}

// Function: Multiplies two numbers and prints their product
void multiplyNumbers(int x, int y) {
    int product = x * y; // Local variable on the stack
    cout << "[multiplyNumbers] Product: " << product << endl;
}

// Main function calls both above functions
int main() {
    int x = 5, y = 10; // Variables on main()'s stack frame
    cout << "[main] x=" << x << ", y=" << y << endl;
    addNumbers(x, y);            // Creates new stack frame
    multiplyNumbers(x, y);       // Creates another stack frame
    cout << "[main] Done!" << endl;
    return 0;
}
Each function creates and destroys its own stack frame for local variables. When main calls addNumbers and multiplyNumbers, their variables live temporarily and are cleaned up automatically.
________________________________________
9. What do you find interesting about how C++ uses stack memory?
The automatic cleanup and speed of stack memory is awesome. Variables only exist for the lifetime of their scope, reducing bugs related to manual memory management.
________________________________________
10. Explain what happens when C++ Compiles a program.
•	Preprocessing: Handles #include files, macros, and expands directives.
•	Compilation: Converts C++ code to machine code, does error checking.
•	Assembly: Turns compiled code into object files.
•	Linking: Combines object files and libraries into a single executable.
•	Loading/Execution: OS loads the executable, sets up memory regions (stack/heap), and starts running from main().

