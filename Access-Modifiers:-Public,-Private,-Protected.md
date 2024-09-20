Class **members** are the functions and variables defined in a class. Access modifiers affect if members of a class can be accessed from outside of the class.

https://www.geeksforgeeks.org/access-modifiers-in-c/

## private:
members declared as private can only be accessed from functions inside the class. Example: you have a public function which allows a member function to be called from an instance (obj.func). The function however has access to private members.

## public:
public members can be accessed from outside of the class. I.e. they can be accessed using dot operator (.) through object instances.

## protected:
protected is similar to private, however it allows children classes to access members of their parent class.