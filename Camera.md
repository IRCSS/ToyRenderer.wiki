
# Camera
Camera class is a container responsible for rendering the objects in the Scene, derived from the Component class. It inherits the Start, Update, Render and GUI functions from its parent class and renders the scene during the OnRender function. The Camera uses the Renderer and the Mesh Renderer class to the render scene. It contains a list of all MeshRenderers which at the moment needs to be updated manually everytime a new GameObject with a MeshRenderer is added to the Scene. During on Renderer, the Camera loops over this MeshRenderer list and renders them in a specific order. 

The order the objects are rendered in the Scene are: 

1.  Set up Front Framebuffer
2.  Clear Buffer (Color + Depth)
3.  Opaque Materials
4. Skybox
5. Transparent Materials
6. Postprocessing stack
7. Blit to Backbuffer


The Camera class also contains the procedural skybox and the post processing stack. The Camera class is responsible for the life time and memory of the Skybox as well as the buffers it creates  and the PostProcessing objects attached to its stack. 

Important methods unique to Camera class are: 

| Function Name |Purpose  |
|--|--|
|void UpdateRenderLists()| Asks the Scene for a renewed list of all the MeshRenderer. Needs to be called once a new batch of objects are added to the Scene |
|void AddPostProcessToStack(Rendering::PostProcess* )| Adds a new Postprocessing effect to the postprocessing stack |
|Matrix4x4 ProjectionMatrix() const| Returns camera projection matrix |
|Matrix4x4 VPMatrix() const| Returns camera Projection*View matrix. The view matrix is the Camera world to local matrix |
|Matrix4x4 VP_NoTranslation_Matrix() const| This is the VP matrix without the translation in the homogeneous space. Used for skybox drawing or anything that should move with the camera but not be rotated with it |

Important member values unique to the  Camera class are: 

| Member Value Name | Purpose  |
|--|--|
| float fov |  Field of View of the camera, used for generation of projection matrix|
|  float nearClip| near clip of the camera, used for clipping and matrix generation  |
| float farClip|  far clip of the camera, used for clipping and matrix generation   |
