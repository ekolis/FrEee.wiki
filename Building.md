# How to build the game! #

For those brave enough to be alpha testers...

## Initial Installation ##

1. Download and install TortoiseHG:

    https://tortoisehg.bitbucket.io/

2. Download and install Visual Studio 2017 Community (this will take a while; you might want to disable some of the options you won't be using, such as mobile development, to save time):

    https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=15

3. In My Documents, there should be a "Visual Studio 2017" folder. Go into that folder in Explorer, then into the "Projects" folder inside it. (If the folders don't exist, try running VS first.)

4. Right-click the background in Explorer. There should be a "TortoiseHG" menu (its icon is a blob of mercury). Click the "Clone" menu inside the TortoiseHG menu.

5. Replace the path in "Source" with this path (leave the path in "Destination" alone):

    https://bitbucket.org/ekolis/freee

6. Click the "Clone" button to download the source code. (This will take a few minutes because it actually downloads the entire history of the game since I started working on it, in case you need to refer back to any older version!) This should create a "FrEee" folder under Projects.

7. In the FrEee folder there should be a file called "FrEee.sln". Double-click it to open it in Visual Studio.

8. Once Visual Studio has finished loading the game, find the dropdown up top that says "Debug" and switch it over to "Release", then press Ctrl-Shift-B to build the game. This will take a little while, but not very long at all if you're used to building C++ apps! You'll probably be prompted to install some "Nuget packages"; those are just libraries that I'm using in the game. Say yes or whatever you need to do to install them.

9. Switch the dropdown back to "Debug", then press F5 to run the game. (The reason you have to make a release build first is because in order to make debug builds quicker, the mod files, graphics, and that sort of thing are only copied when you make a release build.)

10. To run the game again without loading up Visual Studio, you can also run FrEee/FrEee.WinForms/bin/debug/FrEee.exe, assuming there haven't been any changes to the code that you need to compile.

## Pulling Changes ##

When I need to make changes to fix bugs or whatever, but you've already got the game set up, the process is a bit simpler:

1. On the TortoiseHG context menu in Explorer, there is a "Synchronize" option. Click this to bring up the sync screen.

2. If you haven't already done so on a previous sync, click the "Post Pull" button and change the option to "Update". This will make future syncing easier by removing one extra step from the process.

3. Click the "pull" button (it looks like two yellow cylinders with an arrow pointing from the far one to the near one). This will retrieve any changes I (or anyone else) have made, and since the post-pull update option is selected, it will also apply them to your "working copy" (i.e. the actual file system), as opposed to just storing them off somewhere until you're ready to apply them yourself.

4. Open the project in Visual Studio and build it again (Ctrl-Shift-B).

Let me know if you run into any problems!