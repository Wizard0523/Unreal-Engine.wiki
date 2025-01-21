## Casting
An example of how I imagine casting: The player creates a line trace by clicking. The line trace hits another actor, and casts to that actor, calling a function within that actor class. For example, the hit actor could be an enemy, and when it is hit a function to reduce it's hp is called, and if its hp is reduced to 0 then a function is called to remove the enemy

Casting Requires the classes to inherit from a shared class

https://peterleontev.com/blog/unreal_cast/

To understand casting I am going to need to understand Templates in C++ <br>
https://www.geeksforgeeks.org/templates-cpp/

### Syntax/example



## Interfaces

--Can a class inherit from multiple interfaces?

--Can I call a function of an interface class, from another class, if I have a reference?

* interface classes use UINTERFACE macro instead of UCLASS
* interface classes inherit from UInterface instead of UObject

--classes can inherit from multiple classes, however in UE, a class can only inherit from one UClass(UObject?) class. UInterface does not inherit from UClass, a class can inherit from both UClass and UInterface. In this sense two classes may not have the same parent UClass class, but still have some common functionality shared by UInterface.



