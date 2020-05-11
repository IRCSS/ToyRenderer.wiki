Once you have your project [setup for the game](https://github.com/IRCSS/ToyRenderer/wiki/Set-Up), your next step should be to define an [Entry Point ](https://github.com/IRCSS/ToyRenderer/wiki/Entry-Point) for your Game and create a [ToyRendererApp](https://github.com/IRCSS/ToyRenderer/wiki/ToyRendererApp). If you generated your project files using the automated bat file in the release, you will already have a [Starter Scene](https://github.com/IRCSS/ToyRenderer/wiki/Starter-Scene), with a Sandbox application and an entry point. The starter scene is in the SandBoxApp.cpp, with an example of a Scene, Camera, Audio, Mesh loading and procedural geometry. Have a look at this file as reference to see how to set up your application, or rename it and use it as starting point. 

---
In order to create your application from scratch in an empty cpp file, here are step by step. 

### Engine Includes 
Include the ToyRenderer header file. Wherever you want to use ToyRenderer functionality, you need to include the [ToyRenderer.h](https://github.com/IRCSS/ToyRenderer/wiki/ToyRenderer-Header-File). You can also include individual header files, if you only need a specific functionality, but the ToyRenderer header file should contain whatever you need, and you could include it everywhere. 

### Entry Point
Include the EntryPoint.h. The [Entry Point ](https://github.com/IRCSS/ToyRenderer/wiki/Entry-Point) is your main function, the function called when your executable is called. The Entry point is defined in the EntryPoint.h file. You can include this file only once! Include it in the main cpp file where you create your application. 

### ToyRendererApp
Define a class that derives from [ToyRendererApp](https://github.com/IRCSS/ToyRenderer/wiki/ToyRendererApp) class. This class is the container that the engine receives to run your game. The ToyRendererApp has an activeScene of type [Scene](https://github.com/IRCSS/ToyRenderer/wiki/Scene) which you should populate. For example in the constructor, you could create a Scene class, attach all the [GameObjects ](https://github.com/IRCSS/ToyRenderer/wiki/GameObject) / [Components](https://github.com/IRCSS/ToyRenderer/wiki/Components) you want and set it as activeScene. The engine will then run this scene on an update loop. For more info on the game loop, have a look at the [Engine Loop](https://github.com/IRCSS/ToyRenderer/wiki/Engine-Loop) .

### CreateApplication Function
Define a body for the ToyRenderer::CreateApplication(). This is the function which is called in the Entry Point to create the application class which the engine runs every frame. You would want to return an instance of the class you defined on the step above. An example would be: 

     #include <ToyRenderer.h>
    
    // ETNRY POINT -----------------------------
    #include "EntryPoint.h"                         // This is where the main function for the application is
    // ---------------------------------------------
    
    class Sandbox : public ToyRenderer::ToyRendererApp {
    public: 
    	Sandbox() {
    			CLIENT_LOG_INFO("sand box has been initialized");
         	    activeScene = new Scene();
    	}
    	~Sandbox() {
    	}
    };
    
    ToyRenderer::ToyRendererApp* ToyRenderer::CreateApplication() 
    {
    	return new Sandbox();
    }


## Test if Everything is Working
If you stick to the [Starter Scene](https://github.com/IRCSS/ToyRenderer/wiki/Starter-Scene) provided in the SandBoxApp.cpp, if you run the application, you should be in a scene in with blue sky and a movable [Camera ](https://github.com/IRCSS/ToyRenderer/wiki/Camera). If you want to test the an empty scene, scene you have no camera, nothing would be rendered. You could use the [Logging System](https://github.com/IRCSS/ToyRenderer/wiki/Logging) to test if everything was correctly constructed. If it is correctly constructed you would see the "sandbox has been initialized message". 