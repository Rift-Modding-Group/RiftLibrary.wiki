# Importing Into your Project
As of the writing of this page, RiftLibrary isn't available on any Maven repository, so it is highly recommended to (compile this project)[https://github.com/Rift-Modding-Group/RiftLibrary] before doing so.

It should be noted that this method hasn't been tested yet (I wrote this based on previous knowledge), so you might need to do a bit of tinkering or you may ask for help on the Discord.

1. In the root of your mod, create a folder called "lib"
2. Put the compiled .jar file of the mod there
3. In the dependencies section of your build.gradle file, add the following:
```
compileOnly files("libs/<name of RiftLibrary jar file>.jar")
```

# Initializing
Unlike GeckoLib, RiftLibrary requires you to add two methods in two different stages of initialization, which are:
* `RiftLib.initializePre()`, to be placed in your `FMLPreInitializationEvent` event
* `RiftLib.initializeMiddle()`, to be placed in your `FMLInitializationEvent` event