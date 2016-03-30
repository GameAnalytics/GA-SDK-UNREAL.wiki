##Download
Download the latest version of our plugin from this repository.  
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](https://github.com/GameAnalytics/GA-SDK-UNREAL/archive/master.zip) 

##Install

####Using full source version of Unreal Engine (Engine plugin)
Navigate to your Unreal Engine 4 directory and place the GameAnalytics folder under: **\Engine\Plugins\Runtime\Analytics**

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/directory.png)  

Compile the engine with the new plugin.

####Not using full source version of Unreal Engine (Project plugin)
If a **Plugins** subfolder doesn't exist inside your project folder create one. Place the GameAnalytics folder inside the **Plugins** folder. Compile the project.

>:warning:
> The project has to be a C++ project for the plugin to work.

<br>

Restart the Unreal Editor and open the Plugins menu (Window > Plugins). Under Analytics enable the GameAnalytics plugin (and the Blueprint Analytics Framework if you are using blueprint). You will be prompted to restart the editor again.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/enable_plugin.png)  

Finally, add the following to your project’s **DefaultEngine.ini** file (found in the Config folder):<br>
`[Analytics]`<br>
`ProviderModuleName=GameAnalytics`

<br><br>
[**NEXT &nbsp;→**](Project Settings)