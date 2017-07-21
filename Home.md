# API Guide

**To use the API it's as simple as this**
```java
public class Example extends JavaPlugin
{
	@Override
	public void onEnable()
	{
		TabCompletePlus api = TabCompletePlus.getInstance();
                
		CommandData command = new CommandData(getCommand("warp"));
		
		CommandArgumentData argument = new CommandArgumentData("java");
		
		command.addArgument(argument);
		
		api.addCommand(command);
	}
}
```
**In the previous example the API will complete "/warp ja" to "/warp java"**
```java
public class Example extends JavaPlugin
{
	@Override
	public void onEnable()
	{
		TabCompletePlus api = TabCompletePlus.getInstance();
		
		CommandData command = new CommandData(getCommand("time"));
		
		CommandArgumentData argument = new CommandArgumentData("set");
		
		CommandArgumentData subArgument = new CommandArgumentData("day");
		
		argument.addSubargument(subArgument);
		
		command.addArgument(argument);
		
		api.addCommand(command);
	}
}
```
**As you can see, you are able to add a sub argument to an already existing argument**
```java
public class Example extends JavaPlugin
{
	@Override
	public void onEnable()
	{
		TabCompletePlus api = TabCompletePlus.getInstance();
		
		CommandData command = new CommandData(getCommand("tp"));
		
		CommandArgumentData argument = new CommandArgumentData("%PLAYER_NAME%");
		
		command.addArgument(argument);
		
		api.addCommand(command);
	}
}
```
**"%PLAYER_NAME%" is a unique argument, it will make the API capable of completing player names**
```java
public class Example extends JavaPlugin
{
	@Override
	public void onEnable()
	{
		TabCompletePlus api = TabCompletePlus.getInstance();
		
		CommandData command = new CommandData(getCommand("tp"));
		
		CommandArgumentData argument = new CommandArgumentData("%PLAYER_NAME%");
		
		command.addArgument(argument);
		
		argument = new CommandArgumentData("home");
		
		command.addArgument(argument);
		
		api.addCommand(command);
	}
}
```
**Last but not least in this situation we have added both regular and a player name argument, the API will start with the regular arguments first if there isn't any matching arguments then and only then will start looking into player names**