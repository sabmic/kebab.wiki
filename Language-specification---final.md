**KeBab** is a programming language that is in the phase of developing at this moment. The future language was created as a school project but who knows where we will go with it. Sky is the limit! 

KeBab is Turing-complete language supporting C's external functions, that support reading from standart input and writing to standart output. It is case-sensitive and all variables have to be typed.

The name of variables, classes or functions is a string composed of characters, digits or underscores. It can not started with a digit. 

#Reading/Writing to standart input:
* readInt() - reads integer value
* readChar() - reads char value
* print(value) - prints given value that can be: string or one of the primitive types

#Comments
It is possible to use two types of comments:
* // your_comment
* /* your_comment */

##Keywords
Following words are reserverd as keywords and cannot be used as variables: 

boolean, byte, case, char, class, default, do, double, else, elseif, int,short, for, float, if, long,  return, switch, while, AND, OR, NOT

#Types
##Primitive Types
 byte, short, int, long, char,  float, double  
###Examples
* `byte myByte = 2;`
* `short myShort = 10;`
* `int myInt = 12;`
* `long myLong = 34`;
* `char myChar = 'A';`
* `float myFloat = 10.20;`

##Boolean
represents true or false
###Examples
    boolean myBoolean = true;

##String
represents sequence of text
###examples
    string myString = "ahoj";

##Arrays
`type[] my_array`
###Examples
    int[10] my_array;


##Set
`Set<Type> s;`
###Examples
    Set<int> intSet = new Set<int>();
    intSet.insert(10);
    intSet.insertUniqe(10);
    intSet.contains(10);
    intSet.remove(10); 


##Forcycles
* `while ... do {...}`
* `do {...} while (...)`
* `for (...) {...}`
* `foreach (...) {...} - only for Sets`

###Examples
    int counter = 0;
    while (counter < 10) do {
       counter = counter + 1;
    }

    int counter = 0;
    do {
        counter = counter + 1;
    } while (counter < 10);

    int[] myArray;
    int i;
    for (i=0;i<10;i++) {
        int[i] = i;
    }
    int sum = 0;
    foreach(mySet as item) {
        sum = sum + item;
    }

##Conditions
* `if (...) {...}`
* `if (....) {...} else {...}`
* `if (....) {...} elseif (...) {...}`
* `switch (...) : case(...) {...;} case (...) : {...; } default : {....; }`

###Examples
    if (a == 5) {
        a == 2 * a;
    }
    if (a == 10) {
        a == 2 * a;
    } else {
        a == 4 * a;
    }
    if (a == 20) {
        a = 2 * a;
    } elseif (a == 40) {
        a = 4 * a;
    } else {
        a = 8 * a;
    }
    switch (a) :
        case (1) : {
            a = a * 2;
        }
        case (2) : {
            a = a * 4;
        }
        DEFAULT: { 
            a = a * 8;
        }

##Functions
    return_type function nameOfFunctions(type Var1, type Var2, ... type VarX) 
    {
        ....;
        return ....;
    }


##Operators
* +,-,*,/, %
* =, ==, !=, >, <, <>
* NOT, AND, OR, IN

##Example

    class myClass {
        int pom = 0;
        int i = 0;

        int function doubleValue(int a) {
            int result = a * 2;
            return result;
        }
        
        int r = doubleValue(10);
        print(r);

        set<int> intSet;
        intSet.insert(10);
        intSet.insert(20);
        print(intSet.size()); //prints 2
        intSet.insert(10); 
        print(intSet.size()); //prints 3
        intSet.remove(10); 
        print(intSet.size()); //prints 2
        intSet.insertUnique(10); 
        print(intSet.size()); //prints 2
    }