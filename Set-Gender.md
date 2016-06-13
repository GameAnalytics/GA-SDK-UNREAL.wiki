##Set Gender

If your game has information about the player's gender you can submit this to GameAnalytics. You will then be able to get additional information about the types of players which play your game.

####Blueprint

Here is an example of how to set the player's gender in Blueprint.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/set_gender.png)

The Analytics Blueprint Library action used to set a custom dimension is “Set Gender".

Gender must be set to the player's gender (allowed values are "male" or "female").

####From C++ code
```c++
gameanalytics::GameAnalytics::setGender(gameanalytics::EGAGender::male);
```

<!--
<br>
> :information_source:  
> For more information on tracking player genders go here link.
-->

<br><br>
[**NEXT &nbsp;→**](Set Birth Year)