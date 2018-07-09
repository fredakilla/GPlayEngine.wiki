The gplay 3-D framework uses the GPU shader based rendering architecture and uses the OpenGL Shading Language (GLSL). Currently, all the code in graphics-related classes uses the OpenGL hardware device directly.

## Using materials

The `gplay::Material` class is the high level definition of all the rendering information needed to draw a `gplay::MeshPart`. When you draw a `gplay::Model`, the mesh's vertex buffer is applied and for each `gplay::MeshPart` its index buffer(s) and `gplay::Materials` are applied just before the primitives are drawn.

## RenderState and Effects

Each `gplay::Material` consists of a `gplay::RenderState` and a `gplay::Effect`. The `gplay::RenderState` stores the GPU render state blocks that are to be applied, as well as any `gplay::MaterialParameters` to be applied to the `gplay::Effect`. While a `gplay::Material` is typically used once per `gplay::MeshPart`, the `gplay::Effect` is created internally based on the unique combination of selected vertex and fragment shader programs. The `gplay::Effect` represents a common reusable shader program.

## Techniques

Since you can bind only one `gplay::Material` per `gplay::MeshPart`, an additional feature is supported that's designed to make it quick and easy to change the way you render the parts at runtime. 
You can define multiple techniques by giving them different names. 
Each one can have a completely different rendering technique, and you can even change the technique being applied at runtime by using `Material::setTechnique(const char* name)`. 
When a material is loaded, all the techniques are loaded ahead too. 
This is a practical way of handling different light combinations or having lower-quality rendering techniques, such as disabling bump mapping, when the object being rendered is far away from the camera.

## Creating materials

You can create a `gplay::Material` from the simple `gplay::Properties` based .material files. Using this simple file format, you can define your material, specifying all the rendering techniques and pass information.

 

Here is an example of loading a .material file:

 
```c++
Material* planeMaterial = planeNode->getModel()->setMaterial("res/floor.material");
```

## Setting vs. binding material parameters

Once you have created a `gplay::Material` instance, you'll want to get its parameters and then set or bind various values to them. To set a value, get the `gplay::MaterialParameter` and then call the appropriate setValue() method on it. Setting material parameter values is most common in parameters that are based on values that are constants.

Here is an example of setting a value on a parameter:


```c++
material->getParameter("u_diffuseColor")->setValue(Vector4(0.53544f, 0.53544f, 0.53544f, 1.0f));
```

For values that are not constants and are determined from other objects, you'll want to bind a value to it. When binding a value, you are giving the parameter a function pointer that will only be resolved just prior to rendering. In this example, we will bind the forward vector for a node (in view space).


Here is an example of binding a value on a parameter:

 
```c++
material->getParameter("u_lightDirection")->bindValue(lightNode, &Node::getForwardVectorView);
```

## .material files

As you can see in the following .material file, we have one Material, one Technique and one Pass. 
The main parts of this material definition are the shaders, uniforms, samplers and renderState. You will see certain upper case values throughout the file. 
These represent constant enumeration values and can usually be found in the `gplay::RenderState` or `gplay::Texture` class definitions:

```
material duck
{
    technique
    { 
        pass 0
        {
            // shaders
            vertexShader = res/shaders/textured.vert
            fragmentShader = res/shaders/textured.frag
            defines = SPECULAR
           
            // uniforms
            u_worldViewProjectionMatrix = WORLD_VIEW_PROJECTION_MATRIX
            u_inverseTransposeWorldViewMatrix = INVERSE_TRANSPOSE_WORLD_VIEW_MATRIX
            u_cameraPosition = CAMERA_WORLD_POSITION
           
            // samplers
            sampler u_diffuseTexture
            {
                path = res/duck-diffuse.png
                mipmap = true
                wrapS = CLAMP
                wrapT = CLAMP
                minFilter = NEAREST_MIPMAP_LINEAR
                magFilter = LINEAR
            }
            // render state
            renderState
            {
                cullFace = true
                depthTest = true
            }
        }
    }
}
```

## Built-in shaders

The `<gplay-root>/gplay/res/shaders` directory contains a set of the most common shaders used in your games. To reduce shader code duplication the gplay framework also supports declaring including of shader files within vertex and shader program files.

If there is an error compiling the shaders the expanded shader without the definitions is output with an `.err` file extension in the same directory where the file was loaded from.


**Example:**
 
```c++
#include "lib/lighting.frag"
```

## Shader preprocessor definitions

Using preprocessor definitions, the built-in shaders support various features. Adding certain shader definitions (defines=XXX) will require use specific uniform/samplers 'u_xxxxxxx'. You must set these in your vertex stream in your mesh and/or material parameters.

## Property inheritance

When making materials with multiple techniques or passes, you can put any common things, such as renderState or shaders, above the material or technique definitions. 
The `gplay::Property` file format for the .material files supports property inheritance. Therefore, if you put the renderState in the material sections, then all techniques and passes will inherit its definition.
