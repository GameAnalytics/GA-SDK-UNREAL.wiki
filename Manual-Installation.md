## Download
Download the latest version of our plugin from this repository.  
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-UNREAL/archive/master.zip) 

## Manual Installation

There are 2 ways of installing the plugin manually.

- Integrating into the engine **full source version** (editor compiling)
- Installing into a **specific project** (using pre-compiled editor)  

For guidelines on how to install the plugin though Marketplace click [here](Marketplace-Installation)

#### Integrating into the engine full source version (editor compiling)

When using the full source version you compile the Unreal Editor yourself. It is possible to add the plugin at this stage to be **part of the engine** and available for all projects created using that compiled version.   

To do this navigate to your Unreal Engine 4 directory and place the **GameAnalytics** folder inside the folder **\Engine\Plugins\Runtime\Analytics**

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/directory.png)  

Then compile the Engine Editor and the plugin is available.  

 
#### Installing into a specific project (using pre-compiled editor)
A pre-compiled editor can be downloaded through the [Epic Games Launcher](https://www.unrealengine.com/) or built from source. When GameAnalytics is not part of the editor it needs to be **added to the specific project**.

Add the **GameAnalytics** folder to a **\Plugins** subfolder in your **specific project** folder. If this **Plugins** subfolder doesn't exist then create one.
 
Finally compile the project.  

> :information_source:  
> The project has to be a C++ project for the plugin to work.  

 
#### Activating the plugin

- Restart the Unreal Editor
- Open the Plugins menu (Window > Plugins)
- Under Analytics enable the **GameAnalytics** plugin
- Also enable the Blueprint Analytics Framework (if you are using blueprint)

You will be prompted to restart the editor again.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/enable_plugin.png)  

Finally, add the following to your project’s **DefaultEngine.ini** file located in the Config folder.  

```
[Analytics]
ProviderModuleName=GameAnalytics
``` 

### Using GameAnalytics direct from C++ code
If you are planning to use the GameAnalytics SDK direct from C++ code you need to add **GameAnalytics** to **PrivateDependencyModuleNames** and **PrivateIncludePathModuleNames** in your project's *.Build.cs file:

``` c#
PrivateDependencyModuleNames.AddRange(new string[] { "GameAnalytics" });
PrivateIncludePathModuleNames.AddRange(new string[] { "GameAnalytics" });
```

And include the GameAnalytics header file to wherever you are using the SDK:

``` c++
#include "GameAnalytics.h"
``` 

### Compile errors on Unreal Engine v4.15.x
To make our plugin compliant with v4.16+ we had to use some Unreal classes that result in compile errors when using v4.15. Here is how to fix these errors:

#### GameAnalyics.Build.cs
Change `public GameAnalytics(ReadOnlyTargetRules Target) : base(Target)` to `public GameAnalytics(TargetInfo Target)`

#### GameAnalyicsEditor.Build.cs
Change `public GameAnalyicsEditor(ReadOnlyTargetRules Target) : base(Target)` to `public GameAnalyicsEditor(TargetInfo Target)`
 
[**NEXT &nbsp;→**](Project-Settings)