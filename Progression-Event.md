## Progression Events

Progression events are used to measure player progression in the game. They follow a 3 tier hierarchy structure (world, level and phase) to indicate a player's path or place.

#### Blueprint

A Business event should be set up in Blueprint as shown below.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_progress_with_full_hierarchy_and_attributes.png)

The Analytics Blueprint Library action used is “Record Progress with Full Hierarchy and Attributes”.

Progress Type should be set to the status of added progression (must be "start", "complete" or "fail").

The Progress Names array should contain the following values:

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
progression01        | string   | yes       | 1st progression (e.g. world01).
progression02        | string   | no        | 2nd progression (e.g. level01).
progression03        | string   | no        | 3rd progression (e.g. phase01).

The Attributes array may contain an Analytics Event Attribute named "value", with an integer (can be used to track the player's score).

#### From C++ code
```c++
UGameAnalytics::addProgressionEvent(EGAProgressionStatus::start, "level", "wildWest", "day1");
UGameAnalytics::addProgressionEvent(EGAProgressionStatus::complete, "level", "wildWest", "day1", 3);

//example of progression event without using progression02 nor progression03
UGameAnalytics::addProgressionEvent(EGAProgressionStatus::complete, "level1", "", "", 3);
```

 
> :information_source:  
> For more information on the progression event go [here](http://www.gameanalytics.com/docs/ga-data/).

 
[**NEXT &nbsp;→**](Error-Event)