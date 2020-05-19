# Writing Shaders
There are two sides to Shaders in ToyRenderer. One is the container on the CPU side which holds all the Shader information. The other side are the .shader files themselves which are compiled to shader program. This page is about the .shader files and how to write them. 

The .shader files has several sections. Since the parsing is not all that flexible, while writing the file, you should stick with the default template.

### Shader Settings
The first part of the Shader file is the Shader Setting. This section is meant for setting rendering settings in the Shader file, which will be passed on to the Material system or the Shader class. The format for the section is:

    SettingBegin
    #tagIdentifier=tagValue
    SettingEnd
This section can have as many tag Identifier as you want. Each Tag Identifier can only have one Tag Value. Below are a lost of different Tag Identifier. This list will be expanded as time goes on to support different default Material settings. 

| Tag Identifier | Tag Value Explaination  |
|--|--|
| tagName | The tag value of the name is used to load this shader later. For example if you use unlit/texture, you can load the Shader through Shader("unlit/texture") once the Shader has been added to Shader Assembly |

## Shaders
The shader section contains the different sections. This contains the vertex and pixel shader and will be expanded later to support other shader stages.

### Vertex Shader 
This section starts with the #shader vertex identifier and comes after SettingEnd. A layout would be:

 

    #shader vertex
    #version 330 core  // Identifying the OpenGl version
      
    
    layout(location = 0) in vec3 position;  
    uniform mat4 u_MVP;
    
    void main()  
    {  
     gl_Position = u_MVP*vec4(position.xyz, 1.);
    };

It follows all the standard openGL stuff. So you can look that up for specifics of the globals or passing on uniforms/ vertex attributes. 

### Fragment Shader
This section starts with the #shader fragment identifier and comes after the vertex shader section. A layout would be:

    #shader fragment
    #version 330 core // specifying the version 
    
    layout(location = 0) out vec4 color;  
    
    void main()  
    {  
    	
        color = vec4(1.,0.,0.,1.);
    };
