##Project Settings  
To access settings you need to locate and select the **Settings** gameobject. Settings can be found under Resources/GameAnalytics or by going to the menu **Window → GameAnalytics → Select Settings**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/select_settings.png)

<br>
##Account
On the account tab you can **sign up** or **login** to a GameAnalytics account directly in the editor.

> :information_source: <br>
> Read [here](Sign up and login) about signup and login through the editor.

<br>
##Setup
In the Setup tab you specify the **game keys** and the **build** version.  
Additionally you can configure available **custom dimensions** and **resource types**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/setup.png)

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
####Debug Settings
The SDK is designed to be as silent as possible and use few resources. You will therefore not get much information by default when actions or errors occur.  

The SDK consist of Unity code (C# wrapper) that call code inside some native libraries (iOS / Android). When playing in the editor the native code is **not** compiled/used. To get the detailed console output  **generated from native code** it is needed to compile/launch the game in native.


######Info Log Editor
When playing in the editor you will get output whenever an event is **added from Unity code**. It will **not** submit (from native code) as this part of the SDK is not compiled when playing in the editor. The events are not validated yet and you will therefore not get any errors related to validation or authentication.  
> :information_source:
> Use editor debugging when implementing events into your game to verify events are called at the correct place and with the intended data.

<br>
######Info Log Build
The **info log** will output basic information about what is happening when your game is built for native.

<br>
######Verbose Log Build
The **verbose log** will output the event JSON data that is being sent to the GameAnalytics servers when your game is built for native.


<br><br>
[**NEXT &nbsp;→**](GameAnalytics object)