# Components
 A Component is a container used to encapsulate game logic. This can be anything from movement, to audio players/ listeners, animation, camera etc. Components need to be attached to a Gameobject to be run in a Scene. Typically a Gameobject contains several Components which take care of the different aspects of what the Gameobject supposed to be. Component's game logic should be embedded in one of the main functions which is called by the Gameobject: Start,Update, Render and GUI. 

Components lifetime is controlled by the Gameobject it is attached to. The Gameobject destroy the Component and frees its memory upon its own deletion. For that reason Components shouldn't be shared across GameObjects. 

Its main functions are: 
|Function name| Purpose|
|--|--|
| OnStart() | For initialization of game logic and values after the scene construction  |
| OnUpdate() | For running the main CPU orientated Game logic |
| OnRender() | Used for rendering calls to the [RHI](https://github.com/IRCSS/ToyRenderer/wiki/RHI) after the game logic |
| OnGui() | Used for GUI rendering as well as GUI logic|


Its main member values are:
| Member | Purpose |
|--|--|
| Gameobject* | A pointer to the GameObject they are attached to|


