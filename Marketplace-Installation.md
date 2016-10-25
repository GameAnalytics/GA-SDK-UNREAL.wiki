##Marketplace Installation
* Open the Epic Games Launcher
* Click on Marketplace
* Search for **GameAnalytics**
* Click on the GameAnalytics plugin
* Click on the **Free** button and accept the terms and conditions
* Click on the **Install to Engine** button
* Wait for the download to finish
* The plugin is now installed

###Verify plugin
Make sure the Plugin is enabled by clicking Settings &#8594; Plugins.  
Check Installed &#8594; Analytics for **GameAnalytics** plugin.  
Check Built-In &#8594; Analytics for enabling the **Analytics Blueprint Library**.  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/installed_ga_plugin_in_editor.png)  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/enable_blueprint_in_editor.png)  


###Add GameAanalytics as ProviderModuleName
Finally, add the following to your project’s **DefaultEngine.ini** file located in the Config folder.  

```
[Analytics]
ProviderModuleName=GameAnalytics
```


###Using GameAnalytics direct from C++ code
If you are planning to use the GameAnalytics SDK direct from C++ code you need to add **GameAnalytics** to **PrivateDependencyModuleNames** and **PrivateIncludePathModuleNames** in your project's *.Build.cs file:

``` c#
PrivateDependencyModuleNames.AddRange(new string[] { "GameAnalytics" });
PrivateIncludePathModuleNames.AddRange(new string[] { "GameAnalytics" });
```

And include the GameAnalytics header file to wherever you are using the SDK:

``` c++
#include "GameAnalytics.h"
```

<br><br>
[**NEXT &nbsp;→**](Manual Installation)
