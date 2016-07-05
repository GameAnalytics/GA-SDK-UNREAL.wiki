##Design Events

Used to track any type of design event that you want to measure, f.x. GUI elements or tutorial steps. Custom dimensions are not supported for design events.

####Blueprint

Here are three examples of how to set up Design events in Blueprint.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_event.png)

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_event_with_attribute.png)

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_event_with_attributes.png)

The Analytics Blueprint Library actions that can be used to send Design events are: “Record Event”, “Record Event with Attribute” and “Record Event with Attributes”.

For "Record Event" the Event Name is used to identify the event. Otherwise Attribute Name is used to identify the event, and the Attribute Value (which must be a float) is used as the event's number value. This means that you can send multiple events with “Record Event with Attributes”, as shown in the example above.

The event name is a String which can consist of 1 to 5 segments. Segments are seperated by ':' and segments can have a max length of 32. (e.g. segment1:anotherSegment:gold).

####From C++ code
```c++
gameanalytics::unreal::GameAnalytics::addDesignEvent("Enemy:Killed, 3);
```

<br>
> :information_source:  
> For more information on the design event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Set Custom Dimension)