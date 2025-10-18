https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/AIModule/AAIController

https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/APawn

## Why use an AI Controller?
While the pawn class contains functions for basic movement like [AddMovementInput](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/APawn/AddMovementInput) and [FaceRotation](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/APawn/FaceRotation), AIController adds in more complex movement behavior like moving to a specific location or actor. 

### Possessing Pawn:

Inside your blueprint class that inherits from APawn, you can manually set pawn to be auto possessed by AIController, and specify which controller should possess it.

<img width="407" height="294" alt="image" src="https://github.com/user-attachments/assets/da4bb605-7601-4284-808d-7644a2463693" />

## Navigation Mesh
AI controller functions require a navigation mesh?
