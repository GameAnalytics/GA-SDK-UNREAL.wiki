##Business Events

Business events are used to track IAP transactions with real money.

Add a business event without store validation.
``` C#
GameAnalytics.NewBusinessEvent (string currency, int amount, string itemType, string itemId, string cartType)
```

> :information_source:  
> Mobile games can be hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.

<!--
>:information_source: <br>
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->

## Business Events with validation
Receipt validation is supported for the following stores.
 - **App Store** (iOS)
 - **Google Play Store** (Android)

<br>
Add a business event with validation. Examples for iOS / Android.
``` C#
// Android
GameAnalytics.NewBusinessEventGoolge (string currency, int amount, string itemType, string itemId, string cartType, string signature, string receipt)

// iOS - with receipt
GameAnalytics.NewBusinessEventIOS (string currency, int amount, string itemType, string itemId, string cartType, string receipt)

// iOS - with autoFetchReceipt
GameAnalytics.NewBusinessEventIOSAutoFetchReceipt (string currency, int amount, string itemType, string itemId, string cartType)
```
<br>

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. | EndOfLevel

<br>

iOS Fields          | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
receipt          | base64 string  | The App Store receipt. Nil allowed.<br>Read about App Store receipt [here](https://developer.apple.com/library/ios/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html). | nil

<br>
  
Android Fields          | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
signature          | base64 string  | INAPP_DATA_SIGNATURE.<br>Nil allowed.<br>Read about Android signature [here](http://developer.android.com/google/play/billing/billing_reference.html).| nil
receipt          | base64 string  | INAPP_PURCHASE_DATA.<br>Nil allowed.<br>Read about Android receipt [here](http://developer.android.com/google/play/billing/billing_reference.html).| nil

<br>
### iOS with AutoFetchReceipt
The method **NewBusinessEventIOSAutoFetchReceipt** will attempt to locate the latest receipt in iOS native code and submit the event if found. **iOS7+** only.

> :warning:  
> The method **NewBusinessEventIOSAutoFetchReceipt** will ignore business events on devices below **iOS7**. Specify the receipt manually to support older iOS versions.

<br>
> :information_source:  
> Read more information about the business event [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)