# Overview

FrEee now has a plugin architecture! Parts of the code can be replaced with custom implementations (plugins). There are currently a number of interfaces that support plugins; they are listed in the `Plugins.json` file in the stock `Data` directory.

# Creating a Plugin

A plugin is a DLL that contains code compiled against the `FrEee.Core.Domain` and `FrEee.Core.Utility` projects. You can create one by making a C# project in Visual Studio and referencing `FrEee.Core.Domain.dll` and `FrEee.Core.Utility.dll`. The plugin project can contain multiple plugins, each of which is a C# class that satisfies the following criteria:

* The class must implement one of the supported plugin interfaces.
* The class must also implement the `IPlugin<T>` interface, where `T` is the extension interface you're implementing (e.g. `IBattleService`).
  * There is a `Plugin<T>` abstract class you can inherit from which implements `IPlugin<T>`.
  * If you do so, you should override the `Package` property as you probably don't want to get your plugin confused with the default plugins in the `Default` package.
* The class must be decorated with this attribute: `[Export(typeof(IPlugin))]`.

Compile your plugin project and place the DLL in the `Plugins` folder of FrEee.

In the future, hopefully it will also be possible to load plugins from C# and Python scripts, not just compiled DLLs.

If you're modifying one of the default plugins, be sure to build (F6) before running the game; for some reason the plugins aren't automatically built when running the game from Visual Studio (F5).

# Configuring Mod Plugins

To use a plugin in a mod, you'll need to create a `Plugins.json` file in the mod's data folder. You should copy the stock one to that location and edit it to make sure all plugins that you aren't adding are still loaded.

Find the section relating to the extension point you implemented. It should look something like this:

```
{
	"Package": "Default",
	"Name": "BattleService",
	"MinVersion": null,
	"MaxVersion": null
},
```

Change the `Package` and `Name` to the values you set in your plugin:

```
{
	"Package": "MyCustomPlugin",
	"Name": "MyFancyPantsBattleService",
	"MinVersion": null,
	"MaxVersion": null
},
```

And that's it! Now the next time you load your mod, you'll be able to use your plugin.