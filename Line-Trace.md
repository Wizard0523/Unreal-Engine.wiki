**Goal:** Create a line trace from the player camera to a point they are looking at in the distance.


***

### What is the C++ **function** to create a line trace? <br>

GetWorld()->LineTraceSingleByChannel()

so get world returns a world object? and that object has a member function LineTraceSingleByChannel()

### What does LineTraceSingleByChannel() **return?**

A boolean value.

### What arguments does LineTraceSingleByChannel take?

![image](https://github.com/user-attachments/assets/ab4d23a0-4522-40df-9dce-0aed1d1a9590)

1. A reference to FHitResult: https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/Engine/FHitResult?application_version=5.1
2. An FVector start location, i.e. the camera location
3. An FVector end location, i.e. camera location->getForwardVector() * range?
4. ECollision Channel -- the channel to test for collisions?
5. 

https://www.youtube.com/watch?v=VUl0SFMZbEA

### Tangent: where can I find built in UE functions? <br>

https://dev.epicgames.com/documentation/en-us/unreal-engine/API?application_version=5.1
 
