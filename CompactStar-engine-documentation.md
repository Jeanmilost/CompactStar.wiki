Below is a quick documentation about how to start a project using the CompactStar Engine and SDK.

# Create the project
The CompactStar Engine provides a template which may be used as a starting point for a new project. It contains the basic features to render a scene, as well as the exposed functions to load, animate and release the scene.

## Code::Blocks (Windows)
The template is located in the \Templates\CodeBlocks\ folder.

You can also register the template in CodeBlocks, in order to reuse it later, by clicking on the File->Save project as template... menu item, while the project is opened in the editor. Be aware, however, that the new project created from the template need to be deployed in the same folder level as the source template, otherwise you'll have to modify the linked files and third-party libraries manually, in the project properties.

## Embarcadero
The template is located in the \Templates\Embarcadero\ folder.

## Visual Studio (Windows)
The template is located in the \Templates\Visual Studio\ folder.

You can also register the template in Visual Studio, in order to reuse it later. The process to achieve that is described [here](https://docs.microsoft.com/en-us/visualstudio/ide/how-to-create-project-templates?view=vs-2022). Be aware, however, that the new project created from the template need to be deployed in the same folder level as the source template, otherwise you'll have to modify the linked files and third-party libraries manually, in the project properties.

## xCode
The template is located in the /Templates/xCode/ folder.

You can also register the template in Visual Studio, in order to reuse it later. The process to achieve that is described [here](https://medium.com/overapp-ios/create-xcode-templates-c968d4b43f7b).

# Include the SDK
The CompactStar SDK is contained in the SDK folder. You can include all the modules, or only the files you need for your current project, e.g the CSR_Sound module isn't required if you don't plan to play a sound.

The SDK also includes several C++ and Objective-C helper classes, which are located in the Common folder, and may be used to perform several common tasks, as get a default Shader program, initialize and shut down OpenGL, ...

# Link the dependencies
Several third-parties dependencies may be required to work with the CompactStar SDK.
- The [GLEW](http://glew.sourceforge.net/) library is required for all the OpenGL based rendering. This library allows the usage of advanced OpenGL functions implemented since the 2.0 version. To use it, you need to define the \Third-party\glew\include\ path in your project include options, and the \Third-party\glew\lib\Release\\[Win32_x64]\ path in your project link options. **NOTE** that the Embarcadero compilers should point to the Embarcadero link path instead of the Release one.
- The [OpenAL](https://www.openal.org/) library is required for projects which need to play a sound. To use it, you need to define the \Third-party\OpenAL\include\ path in your project include options, and the \Third-party\OpenAL\libs\\[Win32_Win64]\ path in your project link options.
- The [SXMLC](https://github.com/matthieu-labas/sxmlc) library is required to load the Collada models, which are based on the XML standards. To use it, you just need to define the \Third-party\sxml\src\ path in your project include options.

# Cleanup the useless files

# Add the required functions

# Load the shaders

# Load the models

# Create the scene

# Final cleanup

# SDK documentation
You can find the whole SDK documentation [here](https://github.com/Jeanmilost/CompactStar/tree/master/Documentation/html). You just need to open the index.html file in your favorite browser.

Work in progress...
