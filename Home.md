Welcome to the Python-5590 wiki!
ICP-1 Question1
Difference between Python2 and Python3
Integer Division
Python2 will give you a result as a rounded value where as Python3 gives you a value in float if the answer is not rounded
7/5
Python2=1
Python3=1.4

Print Function
Python2 can work even without the parenthesis
Print “Hello World”
Python3 can not work without parenthesis

Unicode:
In Python 2, implicit str type is ASCII. But in Python 3.x implicit str type is Unicode.

Xrange:
Python2 xrange function has been removed from Python3

Exception Handling
try: 
    trying_to_check_error 
except NameError, err: 
    print err, 'Error Caused'   # Would not work in Python 3.x

instead it needs parenthesis and NameError as err

