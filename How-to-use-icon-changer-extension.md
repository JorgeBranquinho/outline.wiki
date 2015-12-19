### Introduction ###
To use the icon changer extension, it is necessary to implement the interface named "_OutlineIcon_". The class implementing such interface will be composed by at least 2 methods: **getType**,**setIcon**.

The method **getType** will return the type of object (e.g. **Class**, **Method**, **Field**) that is going to change.
The method **setIcon**, is where the user can choose which image to set the icons to. It's also in this method that the user can choose to apply some kind of requirements so only the objects that fit such requirements may have their icons changed.

### How do they work? ###

The method **getType** is supposed to return one of the 3 possible choices in the "_OutlineType_"  **Enum Class **, available to use.
By doing this there is no need to cast the object because, we will already know what type it is going to be (e.g. **Class**, **Method**, **Field**).