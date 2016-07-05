##Error Events

Used to track custom error events in the game. You can group the events by severity level and attach a message.

####Blueprint

An Error event should be set up in Blueprint as shown below.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_error_with_attributes.png)

The Analytics Blueprint Library action used is “Record Error with Attributes”.

Error should be set to the severity of the error recorded (must be "debug", "info", "warning", "error" or "critical").

The Attributes array should contain an Analytics Event Attribute named "message" with additional error information.

####From C++ code
```c++
gameanalytics::unreal::GameAnalytics::addErrorEvent(gameanalytics::unreal::EGAErrorSeverity::warning, "crazyHighScore);
```

<br>
> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Design Event)