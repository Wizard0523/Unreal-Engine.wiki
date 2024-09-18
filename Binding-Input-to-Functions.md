# Binding Axes to Functions
1. In Edit -> Project Settings -> Input <br>

create mappings like this: <br>
![image](https://github.com/user-attachments/assets/c574020b-f531-4d62-9cc6-5c6be1e2f039) <br>
Take note of the names.

2. In PlayerCharacter.h declare functions: MoveForwardBackward, and MoveLeftRight. <br>
Each of these functions takes a float as an argument: <br>
![image](https://github.com/user-attachments/assets/4a4fde2b-8073-4df1-8e30-43384ce36bce) <br>

this value corresponds to the scale value in the axis bindings. <br>
Q. Each tick GetAxisValue() is called, and the function is returned as an argument to MoveForwardBack()?
A. 



