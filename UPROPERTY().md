https://dev.epicgames.com/documentation/en-us/unreal-engine/property-specifiers?application_version=4.27

When should I tag properties with specifiers?
* When you want to expose property to details panels or blueprints
* When referencing a UObject?
* 

Tag properties with UPROPERTY() if: <br>
1. you want to expose it to blueprints <br>
or <br>
2. you want to enable garbage collection -- otherwise, C++ does not have garbage collection, i.e. use new and delete

Additional functionality: <br>
1. can tag a property for replication across clients
2. Serialization -- allows properties to be saved and loaded
3. 


Important note about specifiers: <br>
some specifiers are incompatible with others. Example: EditDefaultsOnly is incompatible with any of the "Visible" specifiers

The above website ^^ shows incompatibilities. 
![image](https://github.com/user-attachments/assets/947fa220-5567-41cd-8dc1-7f505b8cd630)


## Common Property Specifiers:

### VisibleAnywhere
properties marked with visibleAnywhere, are visible in all property windows (detail panels?) but is not editable, and is not visible in the Blueprint Graph.

### EditAnywhere
similar to VisibleAnywhere except that the values of the property can be changed

### EditDefaultsOnly
I haven't looked this one up, but it seems to make a variable visible inside of a child blueprint class

### VisibleDefaultsOnly
makes property visible to in blueprint classes, but not instances. Basically, it makes a property visible and read-only

### VisibleInstanceOnly
Alternatively, this makes a property visible within the instance only.

### BlueprintReadOnly and BlueprintReadWrite
these expose properties to the blueprint graph

