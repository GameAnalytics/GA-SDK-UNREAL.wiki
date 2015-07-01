##Project Settings  
To access the GameAnalytics settings you need to go to **Project Settings** and select the GameAnalytics plugin.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/project_settings.png)

<br>
######Account
On the account tab you can **login** to a GameAnalytics account directly in the editor.

> :information_source: <br>
> Read [here](Sign up and login) about signup and login through the editor.

<br>
######Game Key + Secret Key
For each platform you need to configure a set of game keys.
> :information_source:  
> **game key** is a unique identifier for your game.  
> **secret key** is used to protect event data from being tampered with as it travels to the GameAnalytics servers. 

<br>
######Build
Build is used to specify the current version of your game. Specify it using a string.  
Recommended to use a 3 digit version like [major].[minor].[patch] 

> :information_source:  
> The build version should be used for changing **production** builds of the game.  
> We recommend creating a separate game when **implementing** or **testing** the SDK.

<br>
######Custom Dimensions
During gameplay it is possible to set values for 3 different custom dimensions. For each **custom dimension** it is needed specify a whitelist. You cannot set a **custom dimension** value unless it is specified here first.

> :information_source:  
> For more information about **custom dimensions** go [here](http://www.gameanalytics.com/docs/custom-dimensions).

<br>
######Resource Types
When submitting resource events you specify a **resource currency** and **resource item type**. It is needed to specify a whitelist for each of these. You cannot submit a resource event using other values than specified here.

<br>
####Debug
The SDK is designed to be as silent as possible and use few resources. You will therefore not get much information by default when actions or errors occur.  

<br>
######Info Log Build
The **info log** will output basic information about what is happening when your game is built for native.

<br>
######Verbose Log Build
The **verbose log** will output the event JSON data that is being sent to the GameAnalytics servers when your game is built for native.


<br><br>
[**NEXT &nbsp;→**](GameAnalytics object)