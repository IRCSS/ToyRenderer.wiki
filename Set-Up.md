The engine is setup to compile as a DLL. The basic idea is that the game runs as an application and loads the engine as DLL and uses its functionality. 

There are two ways you could use ToyRenderer in your application. Either download the engine from the release [insert link] and link your project dynamically/implicitly to the dll or pull the engine repo and integrate your project and the engine in the same solution.  

## Engine and Game in One Solution
The advantage to this is that you have the engine source code available. You can make changes, compile the engine and run the game with those changes. To ease this the amount of work you would need to do for set up, I have set up a build system with premake. Running the GenerateProjectFiles.bat will generate the visual studio files for you, with a SandBox application with a default scene with an example of mesh loading, audio, camera movement and a procedural sky box.

Of course you might want to change the name of the project from SandBox to something else. To do that simply open the premake5.lua file and edit where you see SandBox to your desired project name. Also go to example folder and rename the sandbox folder there to the same name. Generate the project files again, and you will have a starting point for your project with all the stuff setup. 

If you look at the lua file you will see some of the stuff that the generatefile does, such as setting up the correct defines for platforms, setting up the additional library directory, linking against the third party applications and adding post build commands for copying over the engine dlls, the resources to your executable every time you compile the engine.   


Step by step for the method above: 
1. Pull the repository on your machine. You can also donwload as Zip or fork. 
2. Open Premake5.Lua file, find and replace where ever you see SandBox with your desired project name. 
3. Go to the example folder and rename the folder Sandbox also to your desired name
4. Run GenerateProjectFiles.bat
5. Open the project in Visual Studio 2017 (technically you can open the bat file and generate files for a different IDE or environment however I haven't tested this)
6. Build the solution. 
7. If you run the executable, either from the IDE or by running the exe file in ./ToyRenderer-binaries, you should see a scene with camera, skybox, sound and a cube below the grid. 

If you get a dll missing error, it is probably because the first time building, it tried to copy the dll as it was still not there. Build again, the second time the dll should be there. To make sure it is actually running the post build event, a change needs to be done to the code to trigger that, add a space somewhere in a cpp file. 

## Use the DLL Without the Source Code
The above has the disadvantage that you have the whole engine code in your solution. Although some might like building the engine themselves and be able to edit the source, others might just want to grab the dll and put it an another solution. 

To do that you need to do four things. 
1. You need to make sure the dll, and resource folder is placed right next to your executable 
2. Add the engine header files include folder to your additional include directories 
3. Implicitly link with the ToyRenderer.lib 
4. Set up the [defines](https://github.com/IRCSS/ToyRenderer/wiki/Engine-Defines) for the project, such as the defines for platform, Debug/Release modes etc. 

I would suggest to use post build event to always copy over these files, wherever you build your project.  
