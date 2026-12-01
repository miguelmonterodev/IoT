# Everything Becomes Programmable
When you know some simple programming, you can get Things in the IoT do what you want them to do.
## Basic Programming Concepts
It is common for programmers to create a first draft of a program in no specific programming language. These language-independent programs are focused on the logic rather than in the syntax and are often called algorithms. A flowchart is a common way to represent an algorithm.\
There are two common types of computer software: system software and application software. Application software programs are created to accomplish a certain task or collection of tasks. For example, Cisco Packet Tracer is a network simulation program that allows users to model complex networks and ask “what if” questions about network behavior. System software works between the computer hardware and the application program. It is the system software that controls the computer hardware and allows the application programs to function. Common examples of system software include Linux, Apple OSX, and Microsoft Windows.\
Both system software and application software are created using a programming language. A programming language is a formal language designed to create programs that communicate instructions to computer hardware. These programs implement algorithms which are self-contained, step-by-step sets of operations to be performed. Some computer languages compile their programs into a set of machine-language instructions. C++ is an example of a compiled computer language. Others interpret these instructions directly without first compiling them into machine language. Python is an example of an interpreted programming language.
```python
year = int(input("Enter a year to check if it is a leap year\n"))
if (year % 4) == 0:
    if (year % 100) == 0:
        if (year % 400) == 0:
            print("{0} is a leap year".format(year))
        else:
            print("{0} is not a leap year".format(year))
    else:
        print("{0} is a leap year".format(year))

else:
    print("{0} is not a leap year".format(year))
```
Programming languages utilize variables as dynamic buckets to hold phrases, numbers, or other important information that can be used in coding. Instead of repeating specific values in numerous places throughout the code, a variable can be used. Variables can hold the result of a calculation, the result of a database query, or some other value. This means that the same code will function using different pieces of data without having to be rewritten.\
A variable can also represent a memory location. The expression “a = 10” represents that the value 10 is stored in some location of the computer memory, which is referred to as ‘a’. Variables can be classified into two categories:

- Local Variables -These are variables that are within the scope of a program / function / procedure.
- Global Variables -These are variables that are in the scope for the time of the program’s execution. They can be retrieved by any part of the program.

The most common logic structures are:

- IF - THEN
```python
if (value1 > value2):
    print("Value1 is greater than Value2.")
```
- FOR Loops
```python
for i in range(0, 100):
  print(i+3)
```
- WHILE Loops
```python
while value < 10:
    print("Value is still less than 10")
    value = value + 1
```
## Blockly
Cisco Packet Tracer has incorporated Blockly as one of the programming languages available in its IoT functionality. 
## Prototyping 
Arduino is an open-source physical computing platform based on a simple microcontroller board, and a development environment for writing software for the board. You can develop interactive objects that take input from a variety of switches or sensors to control lights, motors, and other physical objects. Go to [Arduino](https://arduino.cc).\
The Raspberry Pi is a low cost, credit-card-sized computer that plugs into a computer monitor or TV. You operate it using a standard keyboard and mouse. It is capable of doing everything a computer can do, from browsing the internet and playing high-definition video, to making spreadsheets, word-processing, and playing games. Go to [Raspberry Pi](https://www.raspberrypi.org).\
The Beaglebone is very similar to the Raspberry Pi in size, power requirements, and application. The Beaglebone has more processing power than the Raspberry Pi; therefore, it is a better choice for applications with higher processing requirements. Go to [Beaglebone](https://beagleboard.org).\
Finally, Adafruit is a fantastic resource for your IoT projects. They offer a wide variety of electronics components and kits. In addition, the Adafruit website includes many guides on electronic project development that are relevant to students learning about the IoT.




