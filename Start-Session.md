## Start Session

To initialize the GameAnalytics SDK in Blueprint you must first call The Analytics Blueprint Library action called "Start Session".

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/start_session.png)

Note that you should call this action before sending any events.

> :information_source:  
> The Start Session action alone is enough to track general user metrics such as DAU (Daily Active Users), MAU (Monthly Active Users), Retention, etc.

>:warning: <br>
> The SDK should only be initialised via the blueprints. Initialisation via code is not available.

<br><br>
[**NEXT &nbsp;→**](Business Event)