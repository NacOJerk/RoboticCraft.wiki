After creating the Robot Class, we are going to create the path finder, the core of the robot.
The path finder is responsible of all the robot's actions, in this case following the player.
We will start by creating a class, and naming it in this format: "NAMEPathfinder" - In my case "TutorialPathfinder".
After making it's super class BasicPathfinder, make a constructor that receives RobotBase as a parameter.
We would also need to create a private field of the type RobotBase named robot.
```
private RobotBase robot;

public TutorialPathfinder(RobotBase robot){
this.robot = robot;
}
```
If your IDE doesn't ask you to override the methods shouldStart() and updateTask(), do so.

After doing so, return back to the robot class, and in the addPaths() method, after super.addPaths(); add the line:
```
pathManager.addPath(new TutorialPathfinder(this));
```
Your path is now registered in this robot. But we are not done.

***
Now that we have a path finder, we want to make it do something.
First of all, we need to make the shouldStart return true, only if the robot is following. To do so, make the function return this.robot.getIsFollowing or whatever you named your getter.

* _Please note that from now on the code is for explaining only and can throw errors._

The method updateTask() runs every tick, and should contain the execution part of out path finder.
The class RobotBase includes the private field UUID owner. We are going to create a player object using the Bukkit.getPlayer(UUID uuid) method as seen below:
```
@Override
public void updateTask(){
Player owner = Bukkit.getPlayer(this.robot.getOwner());
}
```
After retrieving the player, we can retrieve its location using owner.getLocation().
Every robot is equiped with the internal Minecraft path finder, and can used to set a target.
Using the method this.robot.setTargetLocation(Location loc) we can make the robot find a path to the specified location and walk to it.
Becuase we are using the internal Minecraft system, using NMS was required, but we didn't want it to be version dependent - So we used reflection instead. This is a much better way, but it can throw reflection errors, so you must surround the setTargetLocation() method with a try catch body, or make the method Throwable. Using the first option is preferd.
```
@Override
public void updateTask(){
Player owner = Bukkit.getPlayer(this.robot.getOwner());
try{
this.robot.setTargetLocation(owner.getLocation());
}catch(Exception ex){
ex.printStackTrace();
}
}
```

By doing so we are finished with making a simple executable path finder.

In the next page, we will go over registering the Robot.