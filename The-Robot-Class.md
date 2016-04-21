_I assume that you already created a simple JavaPlugin and a plugin.yml_

Create a class - name it in this format: "RobotNAME" - for this tutorial I will name it RobotTutorial.

After making it's super class RobotBasic, create the required constructor:
```
```public RobotTutorial(Location loc, UUID owner){
super(loc, owner);
}
```

Override the method "addPaths" - we will use it later on.

For the sake of this tutorial, I will recreate the basic robot "follower".
To do so, we need to create the private field "isFollowing", and create a getter and setter.

We are now done with the Robot Class for now. In the next page we will cover the path finder!