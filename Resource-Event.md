##Resource Events

Resources events are used to track your in-game economy. From setting up the event you will be able to see three types of events in the tool. Flow, the total balance from currency spent and rewarded. Sink is all currency spent on items, and lastly source, being all currency rewarded in game.

####Blueprint

A Resource event should be set up in Blueprint as shown below.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_simple_item_purchase_with_attributes.png?cache=1)

The Analytics Blueprint Library action used is “Record Simple Item Purchase with Attributes”.

ItemId should be set to the specific item bought.

The Attributes array should contain the following Analytics Event Attributes:

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
flowType     | enum    | yes       | Add (source) or substract (sink) resource.
currency     | string  | yes       | One of the available currencies set in Project Settings for the GameAnalytics plugin.<br>This string can only contain [A-Za-z] characters.
itemType     | string  | yes       | One of the available item types set in Project Settings for the GameAnalytics plugin.

####From C++ code
```c++
gameanalytics::unreal::GameAnalytics::addResourceEvent(gameanalytics::unreal::EGAResourceFlowType::sink, "gold", 1, "boost", "rainbowBoost");
```

<br>
> :warning:<br>
> Be carefull to **not** call the resource event too often ! <br>
> <br>
> In a game where the user collect coins fairly fast you should **not** call a Source event on each pickup. Instead you should count the coins and send a single Source event when the user either completes or fails the level.

<br>
> :information_source:  
> For more information on the resource event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Progression Event)