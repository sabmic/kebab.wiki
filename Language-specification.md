**KeBab** is a programming language that is in the phase of developing at this moment. The future language was created as a school project but who knows where we will go with it. Sky is the limit! 

KeBab is Turing-complete language supporting C's external functions, that support reading from standart input and writing to standart output. It is case-sensitive and all variables have to be typed.

The name of variables, classes or functions is a string composed of characters, digits or underscores. It can not started with a digit. 

#Comments
It is possible to use two types of comments:
* // your_comment
* /* your_comment */

##Keywords
Following words are reserverd as keywords and cannot be used as variables: 

boolean, break, byte, case, char, class, const, continue, default, do, double, else, elseif, enum,          int,short, for, float, if, long, new,   private,  protected, public, return, switch, this, void, while, AND, OR, NOT, IN, not, in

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
    string myString = "ahoj, ako sa mas?";

##Arrays
`type[] my_array = new type[size]`
###Examples
    int[] my_array = new int[10];

##Object
it is an instance of the class
###Examples
    MyObject myObject = new MyObject(int 10);

##Set
`Set<Type> s = new Set<Type>();`
###Examples
    Set<int> intSet = new Set<int>();
    intSet.insert(10)

##HashMap 
`HashMap<Type, Type> hm = new HashMap<Type, Type>();`
###Examples
    HashMap<int, int> myHashMap = new HashMap<int, int>();
    myHashMap.insert(10,10);

##Forcycles
* `while ... do {...}`
* `do {...} while (...)`
* `foreach (...) {...}`
* `for (...) {...}`

###Examples
    int counter = 0;
    while (counter < 10) do {
       counter = counter + 1;
    }

    int counter = 0;
    do {
        counter = counter + 1;
    } while (counter < 10);

    int[] myArray = new int[10];
    for (int i=0;i<10;i++) {
        int[i] = i;
    }
    int sum = 0;
    foreach(myArray as item) {
        sum = sum + item;
    }

##Conditions
* `if (...) {...}`
* `if (....) {...} else {...}`
* `if (....) {...} elseif (...) {...}`
* `switch (...) : case(...) {...; break;} case (...) : {...; break;} default : {....; break;}`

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
            break;
        }
        case (2) : {
            a = a * 4; 
            break;
        }
        DEFAULT: { 
            a = a * 8; 
            break;
        }

##Classes
* variables and functions: their visibility can be set as private or public (access level)
* has to have contructor 
* class NameOfClass { ... }
* __constructor(...) {...}

###Examples
    class MyClass() {
        private int pom;

        __constructor(int number) {
            this->pom = number;
        }

        int doubleIt(int a) {
            a = 2 * a;
        }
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
* &&, ||
* NOT, AND, OR, IN, and, or

##Example
    class myClass {
        private int pom = 0;
        public int i = 0;

        public int function doubleValue(int a) {
            int result = a * 2;
            return result;
        }
    }

    myClass tralala = new myClass();
    int r = tralala->doubleValue(10);