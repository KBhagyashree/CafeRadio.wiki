# Exercises

### #1: Understanding Constructor and Destructor in Base and Derived Classes 
Set up a git repo to get started and create 2 classes (a base and a derived class). Add print statements to the constructors and destructors of both the classes. In the main create a new derived class object and store it in a base class pointer and simply, delete it. What do you see in the output?

Output:

![Ex#1_Output](https://github.com/KBhagyashree/CafeRadio/blob/feature/EX%231-construtor-destructor/exercise_outputs/EX%231Result.png)

Observation:
The derived class's destructor print statement was not printed.

### #2: Understanding Virtual destructor
Convert the base class destructor into a virtual destructor.

Output:

![EX#2_Output](https://github.com/KBhagyashree/CafeRadio/blob/feature/EX%232-virtual-destructor/exercise_outputs/EX%232Result.png)

Observation:
After the conversion, on deleting the base pointer pointing a derived class object causes the control to flow to the derived class destructor first and then, the base class destructor. 

### References
Basic Constructor, Destructor and Virtual Destructor: http://www.programmerinterview.com/index.php/c-cplusplus/virtual-destructors/

