## Business Events

Business events are used to track IAP transactions with real money.

> :information_source:  
> Mobile games can be hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.

<!--
>:information_source:  
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->

Receipt validation is supported for the following stores.
 - **App Store** (iOS)
 - **Google Play Store** (Android)

#### Blueprint

A Business event should be set up in Blueprint as shown below (Android used in example).

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/record_simple_currency_purchase_with_attributes.png?cache=2)

The Analytics Blueprint Library action used is “Record Simple Currency Purchase with Attributes”.

Game Currency Type should be set to the currency code in ISO 4217 format.

Game Currency Amount should be set to the amount in cents (or the lowest currency denominator).

The Attributes array should contain the following Analytics Event Attributes:

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. | EndOfLevel

 

iOS Fields       | Type    | Description    | Example
:--------------- | :------ | :------------- | :----------
receipt          | base64 string  | The App Store receipt. Nil allowed. Read about App Store receipt [here](https://developer.apple.com/library/ios/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html). | null
autoFetchReceipt | base64 string  |  May replace receipt. Attempts to locate the latest receipt in iOS native code and submit the event if found. iOS7+ only. | true

Android Fields       | Type    | Description    
:--------------- | :------ | :------------- 
signature | base64 string | INAPP_DATA_SIGNATURE.null allowed.Read about Android signature [here](http://developer.android.com/google/play/billing/billing_reference.html). 
receipt | base64 string | INAPP_PURCHASE_DATA.Nil allowed.Read about Android receipt [here](http://developer.android.com/google/play/billing/billing_reference.html). 

### Android receipt json schema

```
{
    "orderId": "<order_id>",
    "packageName": "<package_name>",
    "productId": "<product_id>",
    "purchaseTime": 1484080095335,
    "purchaseState": 0,
    "purchaseToken": "<purchase_token>"
}
```

#### From C++ code

**iOS:**
```c++
#if PLATFORM_IOS
UGameAnalytics::addBusinessEvent("USD", 99, "coinPack", "coinPack100", "shop", "testReceipt");
#endif
```

**Android:**
```c++
#if PLATFORM_ANDROID
UGameAnalytics::addBusinessEvent("USD", 99, "coinPack", "coinPack100", "shop", "testReceipt", "testSignature");
#endif
```

**All platforms:**
```c++
UGameAnalytics::addBusinessEvent("USD", 99, "coinPack", "coinPack100", "shop");
```

## Get receipts using SDKBOX Unreal IAP (Android and iOS)
It is assumed that you have already set up and configured SDKBOX IAP correctly, if not please go [here](http://docs.sdkbox.com/en/unreal/iap/) for more information on how to do this.

Make sure you have enabled user side verification:

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/iap_verification.png)

Here is how to get receipts and to use to send business events so they get marked as valid events:

#### Android
![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/iap_android.png)

#### iOS
![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unreal/iap_ios.png)

So on Android **receiptCipheredPayload** contains the signature needed for the business events and iOS **receiptCipheredPayload** is the receipt.

> :information_source:  
> Read more information about the business event [here](http://www.gameanalytics.com/docs/ga-data/).

 
[**NEXT &nbsp;→**](Resource-Event)