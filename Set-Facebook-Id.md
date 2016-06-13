##Set Facebook Id

If your game has Facebook integration you can submit the Facebook Id to GameAnalytics. You will then be able to get additional information about the types of players which play your game.

####Blueprint

Here is an example of how to set the Facebook Id in Blueprint.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/set_facebook_id.png)

The Analytics Blueprint Library action used to set a custom dimension is “Record Event with Attribute”.

Attribute Name must be set to "facebook". Attribute Value is used for the actual Facebook id.

####From C++ code
```c++
gameanalytics::GameAnalytics::setFacebookId("helloWorld");
```

<!--
<br>
> :information_source:  
> For more information on using the Facebook Id go here link.
-->

<br><br>
[**NEXT &nbsp;→**](Set Gender)