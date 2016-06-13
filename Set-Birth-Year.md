##Set Birth Year

If your game has information about the player's birth year you can submit this to GameAnalytics. You will then be able to get additional information about the types of players which play your game.

####Blueprint

Here is an example of how to set the player's birth year in Blueprint.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/set_age.png)

The Analytics Blueprint Library action used to set a custom dimension is “Set Age".

Age must be set to the player's birth year (f.x. 1984).

####From C++ code
```c++
gameanalytics::GameAnalytics::setBirthYear(1984);
```

<!--
<br>
> :information_source:  
> For more information on tracking player age go here link.
-->