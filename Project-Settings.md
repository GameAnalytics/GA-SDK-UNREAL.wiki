##Project Settings  
To access the GameAnalytics settings you need to go to **Project Settings** and select the GameAnalytics plugin.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/project_settings.png?cache=2)

<br>
######Account
On the account tab you can **login** to a GameAnalytics account directly in the editor. If you do not already have a GameAnalytics account you can sign up [here](http://go.gameanalytics.com/signup).

Login through Project Settings allows you to select your studio and game for each platform, to automatically retrieve your game keys.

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
######Use custom id
The SDK will automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 

Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime.

Use the following piece of code to set the custom user id:
``` c++
 gameanalytics::GameAnalytics::configureUserId("user1234567879");
```
Or via Blueprint like this:

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/custom_user_id.png)

> :information_source:  
> When using custom id you need to remember GameAnalytics will first be fully initialized when you have set the custom id. No events can be sent before GameAnalytics is fully initialized. 

<br>
######Info Log Build
The **info log** will output basic information about what is happening when your game is built for native.

<br>
######Verbose Log Build
The **verbose log** will output the event JSON data that is being sent to the GameAnalytics servers when your game is built for native.


<br><br>
[**NEXT &nbsp;→**](iOS Build)