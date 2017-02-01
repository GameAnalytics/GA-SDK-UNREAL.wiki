##Set Custom Dimension

Sets one of three custom dimensions. The value used must be defined in the GameAnalytics tab under Project Settings.

####Blueprint

Here is an example of how to set a custom dimension in Blueprint.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_event_with_attribute_custom.png)

The Analytics Blueprint Library action used to set a custom dimension is “Record Event with Attribute”.

Attribute Name must be set to either "custom1", "custom2" or "custom3". Attribute Value must be set to one of the available values for that custom dimension, defined in the GameAnalytics tab under Project Settings. To reset any of the current custom dimensions just set it to empty string.

####From C++ code
```c++
UGameAnalytics::setCustomDimension01("fish"); // set custom dimension 1 to 'fish'
UGameAnalytics::setCustomDimension01(""); // reset custom dimension 1
```

<br>
> :information_source: <br>
> Read more about custom dimensions [here](http://www.gameanalytics.com/docs/custom-dimensions).


<br><br>
[**NEXT &nbsp;→**](Set Facebook Id)