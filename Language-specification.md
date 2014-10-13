**KeBab** is a programming language that is in the phase of developing at this moment. The future language was created as a school project but who knows where we will go with it. Sky is the limit! 

KeBab is Turing-complete language supporting C's external functions, that support reading from standart input and writing to standart output. It is case-sensitive and all variables have to be typed.

The name of variables, classes or functions is a string composed of characters, digits or underscores. It can not started with a digit. 

#Comments
It is possible to use two types of comments:
* // your_comment
* /* your_comment */

##Keywords
Following words are reserverd as keywords and cannot be used as variables: 

boolean, break, byte, case, char, class, const, continue, default, do, double, else, elseif, enum,          int,short, for, float, if, long, new,   private,  protected, public, return, switch, this, void, while

#Types
##Primitive Types
 byte, short, int, long, char,  float, double  
###Examples
`byte myByte = 2;`
`short myShort = 10;`
`int myInt = 12;`
`long myLong = 34`;
`char myChar = 'A';`
`float myFloat = 10.20;`

##Boolean
represents true or false
###Examples
`boolean myBoolean = true;`

**String**
represents sequence of text

**Arrays**
type[] my_array = new type[size]

**Object**
it is an instance of the class

**Set**
Set<Type> s = new Set<Type>();

**HashMap** 
HashMap<Type, Type> hm = new HashMap<Type, Type>();

**Forcycles**
* while ... do {...}
* do {...} while (...)
* foreach (...) {...}
* for (...) {...}

**Conditions**
* if (...) {...}
* if (....) {...} else {...}
* if (....) {...} elseif (...) {...}
* switch: case (...) : {...} break; case (...) : {...} break; default : {....} break;

**Classes**
** class NameOfClass { ... }
** __constructor(...) {...}

**Functions**
return_type function nameOfFunctions(type Var1, type Var2, ... type VarX) {
  ....;
  return ....;
}

**Classes**
* variables and functions: their visibility can be set as private or public (access level)
* has to have contructor 

**Operators**
* +,-,*,/, %
* =, ==, !=, >, <, <>
* &&, ||
* NOT, AND, OR, IN

**Example**
class myClass {
  private int pom = 0;
  public int i = 0;

  public int function doubleValue(int a) {
    int result = a * 2;
    return result;
  }

}

myClass tralala = new myClass();
int r = tralala->doubleValue(10)
