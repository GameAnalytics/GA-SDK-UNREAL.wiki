##Unreal plugin download
Download the latest version of our plugin directly from our servers.  
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](http://download.gameanalytics.com/unity/GA_SDK_UNITY.unitypackage) 

Navigate to your Unreal Engine 4 directory and unpack the GameAnalytics folder under: **\Engine\Plugins\Runtime\Analytics**

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/directory.png)  

Restart the Unreal Editor and open the Plugins menu (Window > Plugins). Under Analytics enable the GameAnalytics plugin (and the Blueprint Analytics Framework if you are using blueprint). You will be prompted to restart the editor again.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/enable_plugin.png)  

Finally, add the following to your project’s **DefaultEngine.ini** file (found in the Config folder):
`[Analytics]`<br>
`ProviderModuleName=GameAnalytics`

##Repository download
You can also download all the files directly from the repository. Use the "Download ZIP" button.

<br><br>
[**NEXT &nbsp;→**](Project Settings)