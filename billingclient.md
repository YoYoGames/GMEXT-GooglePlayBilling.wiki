<a id="top"></a>

# **BillingClient**

> **Google Play Billing package:** [com.android.billingclient.api](https://developer.android.com/reference/com/android/billingclient/api/package-summary)

## Functions

These are the functions available in the Google Play Billing extension:

* [GPBilling_Init](billingclient#gpbilling_init)
* [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore)
* [GPBilling_IsStoreConnected](billingclient#gpbilling_isstoreconnected)
* [GPBilling_GetStatus](billingclient#gpbilling_getstatus)
* [GPBilling_AddProduct](billingclient#gpbilling_addproduct)
* [GPBilling_AddSubscription](billingclient#gpbilling_addsubscription)
* [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts)
* [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions)
* [GPBilling_PurchaseProduct](billingclient#gpbilling_purchaseproduct)
* [GPBilling_PurchaseSubscription](billingclient#gpbilling_purchasesubscription)
* [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase)
* [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct)
* [GPBilling_Sku_GetDescription](billingclient#gpbilling_sku_getdescription)
* [GPBilling_Sku_GetFreeTrialPeriod](billingclient#gpbilling_sku_getfreetrialperiod)
* [GPBilling_Sku_GetIconUrl](billingclient#gpbilling_sku_geticonurl)
* [GPBilling_Sku_GetIntroductoryPrice](billingclient#gpbilling_sku_getintroductoryprice)
* [GPBilling_Sku_GetIntroductoryPriceAmountMicros](billingclient#gpbilling_sku_getintroductorypriceamountmicros)
* [GPBilling_Sku_GetIntroductoryPriceCycles](billingclient#gpbilling_sku_getintroductorypricecycles)
* [GPBilling_Sku_GetIntroductoryPricePeriod](billingclient#gpbilling_sku_getintroductorypriceperiod)
* [GPBilling_Sku_GetOriginalJson](billingclient#gpbilling_sku_getoriginaljson)
* [GPBilling_Sku_GetOriginalPrice](billingclient#gpbilling_sku_getoriginalprice)
* [GPBilling_Sku_GetOriginalPriceAmountMicros](billingclient#gpbilling_sku_getoriginalpriceamountmicros)
* [GPBilling_Sku_GetPrice](billingclient#gpbilling_sku_getprice)
* [GPBilling_Sku_GetPriceAmountMicros](billingclient#gpbilling_sku_getpriceamountmicros)
* [GPBilling_Sku_GetPriceCurrencyCode](billingclient#gpbilling_sku_getpricecurrencycode)
* [GPBilling_Sku_GetSubscriptionPeriod](billingclient#gpbilling_sku_getsubscriptionperiod)
* [GPBilling_Sku_GetTitle](billingclient#gpbilling_sku_gettitle)
* [GPBilling_Sku_GetType](billingclient#gpbilling_sku_gettype)
* [GPBilling_Purchase_GetState](billingclient#gpbilling_purchase_getstate)
* [GPBilling_Purchase_GetSignature](billingclient#gpbilling_purchase_getsignature)
* [GPBilling_Purchase_VerifySignature](billingclient#gpbilling_purchase_verifysignature)
* [GPBilling_Purchase_GetOriginalJson](billingclient#gpbilling_purchase_getoriginaljson)
* [GPBilling_QueryPurchasesAsync](billingclient#gpbilling_querypurchasesasync)

## Structs

These are the structs returned by the Google Play Billing extension:

* [sku_details](billingclient#sku_details)
* [purchase](billingclient#purchase)

## Constants

These are the constants used by the Google Play Billing extension:

* [gpb_event_type](billingclient#gpb_event_type)
* [gpb_error_type](billingclient#gpb_error_type)
* [gpb_purchase_state](billingclient#gpb_purchase_state)
* [gpb_purchase_skutype](billingclient#gpb_purchase_skutype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Init

This function initialises the Google Play Billing API.

> [!NOTE]
>
>  By default this is set as the extension's Init function and called automatically. You can also call the function yourself manually. Subsequent calls to the function won't do anything.

<br>

**Syntax:**

> ```gml
> GPBilling_Init()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
GPBilling_Init();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_ConnectToStore

This function will attempt to connect the Google Play Billing API with the Play Store.

The function will return one the [gpb_error_type](billingclient#gpb_error_type) constants to inform you of the status of the connection attempt.

This function **must be called before calling any other IAP functions** and the return status should be `gpb_no_error`. This does not, however, mean that the Store is available, only that the connection *attempt* has been successful. Before you can successfully define, query or purchase any products, you must ensure that the connection is valid.

To check the availability of the Play Store, the function will also trigger one of two callbacks in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_ConnectToStore()
> ```

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

If the initial returned status is `gpb_no_error`.

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|`gpb_store_connect` or `gpb_store_connect_failed`, depending on whether a connection could be made to the Play Store.|

<br>

**Example:**

In this extended example, we first send an API request to connect to the store in some event. This would normally be done in the [Create Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm) of a dedicated controller object that is one of the first things created in your game:

```gml
/// Create Event
var _init = GPBilling_ConnectToStore();
if (_init == gpb_error_unknown)
{
    show_debug_message("ERROR - Billing API Has Not Connected!");
    alarm[0] = game_get_speed(gamespeed_fps) * 10;
}
```

> [!NOTE]
>
>  If the connection request has failed, then we can – for example - call an [alarm](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/Instance_Variables/alarm.htm), where we can call this same code again to test for store connection periodically.

Assuming the API has correctly requested a store connection, it will trigger an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) where you can check to see if the API has successfully connected to the Google Play Store or not:

```gml
if(os_type != os_android) exit;

var _event_id = async_load[? "id"];
switch (_event_id)
{
    // ...

    case gpb_store_connect:
        // At this point we have just finished connecting to the store so we need to:

        // 1) Add the products to the local IAP
        GPBilling_AddProduct(IAP_100gems);
        GPBilling_AddProduct(IAP_noads);
        GPBilling_AddSubscription(IAP_premium);

        // 2) Query purchase data (async)
        GPBilling_QueryPurchasesAsync(gpb_purchase_skutype_inapp);

        // 3) Query products and subscriptions
        // (required to use 'GPBilling_Sku_GetOriginalJson')
        GPBilling_QueryProducts();
        GPBilling_QuerySubscriptions();
        break;

    case gpb_store_connect_failed:
        // Store has failed to connect, so try again periodically
        alarm[0] = game_get_speed(gamespeed_fps) * 10;
        break;

    // ...
}
```

In the above example, if the store connection fails, you'll see we set an alarm, setting it to count down 10 seconds. In this event we can then try to initialise the store once more using the same code that we have in the [Create Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm), shown above.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_IsStoreConnected

This function checks if the Google Play Billing API currently has a connection to the Google Play Store. The function will return `true` if it has and `false` if it hasn't.

> [!NOTE]
>
>  If there is no connection, **you should not permit any further Google Play Billing API function calls** and you could also disable or hide any purchase options for the user in your game UI until the connection has been re-established.
> In general, you should always call this function and check connectivity before doing any interactions with the Billing API.

<br>

**Syntax:**

> ```gml
> GPBilling_IsStoreConnected()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
/// Left Mouse Released event
if (!GPBilling_IsStoreConnected()) exit;

GPBilling_PurchaseSubscription(product_id);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_GetStatus

This function returns the status of the Google Play Billing extension.

The status can be one of `gpb_no_error`, `gpb_error_not_initialised` or `gpb_error_no_skus`.

<br>

**Syntax:**

> ```gml
> GPBilling_GetStatus()
> ```

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Example:**

```gml
GPBilling_GetStatus();
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_AddProduct

This function can be used to add a **consumable** product to the internal product list for purchase. You supply the Product ID (as a string, the same as the product ID on the Google Play Console for the game), and the function will return either `gpb_error_unknown` or `gpb_no_error`.
For subscription products, you should be using the function [GPBilling_AddSubscription](billingclient#gpbilling_addsubscription).

> [!NOTE]
>
>  There is no difference between a consumable and a non-consumable product as far as the API is concerned. So, for non-consumable IAPs – like a "no ads" IAP, for example – you simply don't call the [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct) function on it. However, non-consumables should still be acknowledged using the [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase) function when purchased.

<br>

**Syntax:**

> ```gml
> GPBilling_AddProduct(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) of the IAP product to add.|

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Example:**

The following code is being called from the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) when it has been triggered by the function [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore):

```gml
var _eventId = async_load[? "id"];
switch (_eventId)
{
    // ...

    case gpb_store_connect:
        GPBilling_AddProduct(IAP_100gems);
        GPBilling_AddProduct(IAP_noads);
        GPBilling_AddSubscription(IAP_premium);

        GPBilling_QueryProducts();
        GPBilling_QuerySubscriptions();
        break;

    // ...
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_AddSubscription

This function can be used to add a **subscription** product to the internal product list for purchase. You supply the Product ID (as a string, the same as the product ID on the Google Play Console for the game), and the function will return one of the constants listed below.

The function returns either `gpb_error_unknown` or `gpb_no_error`.

For consumable products, you should be using the function [GPBilling_AddProduct](billingclient#gpbilling_addproduct).

<br>

**Syntax:**

> ```gml
> GPBilling_AddSubscription(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) to add.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

The following code is being called from the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) when it has been triggered by the function [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore).

```gml
var _eventId = async_load[? "id"];
switch (_eventId)
{
    // ...

    case gpb_store_connect:
        GPBilling_AddProduct(IAP_100gems);
        GPBilling_AddProduct(IAP_noads);
        GPBilling_AddSubscription(IAP_premium);

        GPBilling_QueryProducts();
        GPBilling_QuerySubscriptions();
        break;

    // ...
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_QueryProducts

This function can be used to query the state of any **consumable** products (for subscriptions, please use the function [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions)).

This function will generate an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) where the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map `"id"` key holds the constant `gpb_product_data_response`, as well as the key `"json_response"`.

> [!NOTE]
>
>  You should NOT call this function at the same time as the equivalent subscription query, as this may cause the Google API to error. Instead, call one function, and then in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) callback, call the other function if you need to.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_QueryProducts()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The value `gpb_product_data_response`|
|json_response|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the response data:<br><br>* `"success"` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) - Whether the query was successfully processed<br>* `"skuDetails"`([Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [sku_details](billingclient#sku_details)) - An array containing the details of every activated IAP product|

<br>

**Example:**

The following code is being called from the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) when it has been triggered by the function [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore).

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    // ...

    case gpb_store_connect:
        GPBilling_AddProduct(IAP_100gems);
        GPBilling_AddProduct(IAP_noads);
        GPBilling_AddSubscription(IAP_premium);

        GPBilling_QueryProducts();
        GPBilling_QuerySubscriptions();
        break;

    // ...
}
```

The query products function will then trigger another call to the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm), which can be parsed by adding another case to the switch statement, this time checking the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) key `"id"` for the constant `gpb_product_data_response`. Something like this:

```gml
case gpb_product_data_response:
    var _json = async_load[? "response_json"];
    var _response_data = json_parse(_json);
    if (_response_data.success)
    {
        var _sku_detail, _arr_sku_details = _response.skuDetails;
        for (var i = 0; i < array_length(_arr_sku_details); ++i)
        {
            _sku_detail = _arr_sku_details[i];
            show_debug_message($"{_sku_detail.title} ({_sku_detail.productId})\n-----\n");
            show_debug_message($"{_sku_detail.description}");
            show_debug_message($"{_sku_detail.price}");
        }
        GPBilling_QuerySubscriptions();
    }
    break;
```

> [!NOTE]
>
>  After parsing the returned product data, we then call the equivalent query function for subscriptions, and then when that triggers another asynchronous callback we'd call the function [GPBilling_QueryPurchasesAsync](billingclient#gpbilling_querypurchasesasync) to check for any purchases that haven't been consumed.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_QuerySubscriptions

This function can be used to query the state of any **subscription** products (for consumables, please use the function [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts)).

This function will generate an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) where the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map `"id"` key holds the constant `gpb_subscription_data_response`, as well as the key `"json_response"`. This key contains a JSON object string that holds an [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [sku_details](billingclient#sku_details) structs.

The DS map for each individual product will contain the following keys:

> [!NOTE]
>
>  You should NOT call this function at the same time as the equivalent products query, as this may cause the Google API to error. Instead, call one function, and then in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) callback, call the other function if you need to.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_QuerySubscriptions()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The value `gpb_product_data_response`|
|json_response|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the response data:<br><br>* `"success"` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) - Whether the query was successfully processed<br>* `"skuDetails"`([Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [sku_details](billingclient#sku_details)) - An array containing the details of every activated IAP product|

<br>

**Example:**

The following code is being called from the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) when it has been triggered by the function [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore).

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
    {
    case gpb_store_connect:
        GPBilling_AddSubscription(global.IAP_PurchaseID[0]);
        GPBilling_AddSubscription(global.IAP_PurchaseID[1]);
        GPBilling_QuerySubscriptions();
        break;
    }
```

The query subscriptions function will then trigger another call to the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm), which can be parsed by adding another case to the switch statement, this time checking the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) key `"id"` for the constant `gpb_subscription_data_response`, something like this:

```gml
case gpb_subscription_data_response:
    var _json = async_load[? "response_json"];
    var _response_data = json_parse(_json);
    if (_response_data.success)
    {
        var _arr_sku_details = _response.skuDetails;
        for (var i = 0; i < array_length(_arr_sku_details); ++i)
        {
            var _sku_detail = _arr_sku_details[i];
            show_debug_message($"{_sku_detail.title} ({_sku_detail.productId})\n-----\n");
            show_debug_message($"{_sku_detail.description}");
            show_debug_message($"{_sku_detail.price}");
        }
        GPBilling_QueryPurchasesAsync(gpb_purchase_skutype_inapp);
    }
    break;
```

> [!NOTE]
>
>  After parsing the returned subscription data, we then call the function [GPBilling_QueryPurchasesAsync](billingclient#gpbilling_querypurchasesasync) to check for any purchases that haven't been consumed. If you haven't already queried consumable products, then you should probably do that first, then in the corresponding [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) callback, you'd check the purchase status.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_PurchaseProduct

This function sends a purchase request to the Billing API and attempts to purchase the product with the given ID. The ID value should be a string and is the product identifier name on the Google Play Console, for example `"buy_100_gold"`. The function will return one of the constants listed below to indicate the initial status of the purchase request, and then an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) will be triggered with the callback.

The function returns one of `gpb_error_not_initialised`, `gpb_error_no_skus`, `gpb_error_selected_sku_list_empty` or `gpb_no_error`.

The [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) callback will return the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map, which will contain an `"id"` key with the constant `gpb_iap_receipt` for a purchase request, as well as the key `"response_json"`, which will contain a JSON formatted string with the purchase data.

Keep in mind that any NON-consumable purchases will also have the purchased state (1), as the Google Billing API makes no distinction between consumable and non-consumable and it's up to you to decide when and if a purchase is consumed. However, **all purchases must be *acknowledged* within 2 days of purchase**, even if they are not being consumed. This is done automatically when a consumable is used, however for non-consumables this must be done using the function [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase). If you do not acknowledge a purchase within 2 days, it will be refunded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_PurchaseProduct(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the product as shown on the Google Play Console.|

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The constant `gpb_iap_receipt`|
|response_json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the response data:<br><br>* `"success"` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) - Whether the query was successfully processed<br>* `"purchases"`([Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [purchase](billingclient#purchase)) - An array containing the details of every purchase. Only present if `"success"` is `true`.|

<br>

**Example:**

The following code would be used in (for example, but not limited to) a mouse pressed event to purchase a product:

```gml
/// Mouse Left Pressed Event
if (!GPBilling_IsStoreConnected()) exit;

GPBilling_PurchaseProduct(product_id);
```

You would then have something like the following code in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) to deal with the purchase callback.

> [!NOTE]
>
>  The following code shows a simple purchase verification scheme, however you should ideally verify the purchase with an HTTP call to your server, supplying the returned token string, and then consume the purchase when you receive verification in the [Http Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/HTTP.htm).

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case gpb_iap_receipt:
        var _json = async_load[? "response_json"];
        var _response_data = json_parse(_json);
        if (_response_data.success)
        {
            var _purchases = _response_data.purchases;
            for (var i = 0; i < array_length(_purchases); ++i)
            {
                var _purchase = _purchases[i];
                var _ptoken = _purchase.purchaseToken;
                var _sig = GPBilling_Purchase_GetSignature(_ptoken);
                var _pjson = GPBilling_Purchase_GetOriginalJson(_ptoken);
                if (GPBilling_Purchase_VerifySignature(_pjson, _sig))
                {
                    GPBilling_ConsumeProduct(_ptoken);
                    array_push(global.CurrentTokens, _ptoken);
                    array_push(global.CurrentProducts, _purchase.productId);
                }
            }
        }
        break;

    // ...
}
```

> [!NOTE]
>
>  We store the purchase tokens and product IDs of those products we consume or acknowledge in global arrays. This is done so that we can track the purchases correctly when the consumed or acknowledged response comes back (see the functions [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase) and [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct) for more details).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_PurchaseSubscription

This function will send a subscription purchase request to the Billing API and attempt to subscribe to the product with the given ID. The ID value should be a string and is the subscription identifier name on the Google Play Console, for example `"improved_version"`. The function will return one of the constants listed below to indicate the initial status of the subscription request, and then an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) will be triggered with the callback.

The function returns one of `gpb_error_not_initialised`, `gpb_error_no_skus`, `gpb_error_selected_sku_list_empty` or `gpb_no_error`.

The [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) callback will return the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map, which will contain an `"id"` key with the constant `gpb_iap_receipt` for a purchase request, as well as the key `"response_json"`, which will contain a JSON formatted string with the purchase data.

> [!NOTE]
>
>  Keep in mind that **all subscription purchases must be *acknowledged* within 2 days of purchase**, using the function [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase). If you do not acknowledge a purchase within 2 days, it will be refunded. 

> [!NOTE]
>
>  After the initial purchase, the subscription will be renewed automatically by Google, and all you have to do is query the subscription state each time the game starts to unlock or block any additional content as required.

> __:warning: IMPORTANT__ Setting up and using subscriptions requires an external server to be able to communicate with your app and with the Google Play servers for verification and other purposes. This is outside of the scope of this documentation and instead we refer you to the following documents:
 > * [Google Developer Docs: Add Subscription-Specific Features](https://developer.android.com/google/play/billing/billing_subscriptions)
 > * [Google Developer Docs: Verify A Purchase On A Server](https://developer.android.com/google/play/billing/billing_library_overview#Verify-purchase)

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_PurchaseSubscription(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the product as shown on the Google Play Console.|

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The constant `gpb_iap_receipt`|
|response_json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the response data:<br><br>* `"success"` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) - Whether the query was successfully processed<br>* `"purchases"` ([Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [purchase](billingclient#purchase)) - An array containing the details of every purchase. Only present if `"success"` is `true`.|

<br>

**Example:**

The following code would be used in (for example, but not limited to) a mouse pressed event to purchase a product:

```gml
/// Mouse Left Pressed Event
if (!GPBilling_IsStoreConnected()) exit;

GPBilling_PurchaseSubscription(product_id);
```

You would then have something like the following code in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) to deal with the purchase callback.

> [!NOTE]
>
>  The following code shows a simple purchase verification scheme, however you should ideally verify the purchase with an HTTP call to your server, supplying the returned token string, and then consume the purchase only when you receive verification in the [Http Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/HTTP.htm).

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case gpb_iap_receipt:
        var _json = async_load[? "response_json"];
        var _response_data = json_parse(_json);
        if (_response_data.success)
        {
            var _purchases = _response_data.purchases;
            for (var i = 0; i < array_length(_purchases);  ++i)
            {
                var _purchase = _purchases[i];
                var _ptoken = _purchase.purchaseToken;
                var _sig = GPBilling_Purchase_GetSignature(_ptoken);
                array_push(global.CurrentTokens, _ptoken);
                array_push(global.CurrentProduct, _purchase.productId);

                // SERVER VERIFICATION CODE HERE
                // Here you would send the token and signature to
                // your servers for verification with the Google
                // Play API and then return the result, which would
                // then be received in an Asynchronous HTTP event.
                // Once received, the subscription can then
                // be acknowledged, and content, bonuses, etc.
                // can be unlocked in your game.
            }
        }
        break;
}
```

> [!NOTE]
>
>  We store the purchase tokens and product IDs of those products we consume or acknowledge in global arrays. This is done so that we can track the purchases correctly when the consumed or acknowledged response comes back (see the functions [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase) and [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct) for more details).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_AcknowledgePurchase

This function acknowledges a purchase or subscription.

The function returns either `gpb_no_error` or `gpb_error_unknown`.

When you receive a notification that a purchase has been made, it needs to be acknowledged with the Google servers within 2 days, otherwise it is refunded. This is done automatically for consumable purchases when you call the function [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct), but for non-consumable and subscriptions, you must call this function to let Google know the purchase has been received correctly.

On calling the function initially, it will return one of the constants listed below to inform you of the request status, and if this is `gpb_no_error` then an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) will be triggered where the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map will have the key `"id"` which will correspond to the extension constant `gpb_acknowledge_purchase_response`. Additionally, the map will have the key `"response_json"` which will be a JSON string that can be converted into a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_AcknowledgePurchase(purchase_token)
> ```

|Argument|Type|Description|
|----|----|----|
|purchase_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique string token for the purchase being acknowledged.|

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The constant `gpb_acknowledge_purchase_response`.|
|response_json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the details of the acknowledgement.<br><br>* `"responseCode"` ([Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) - This can be checked before proceeding to deal with the acknowledgement response. It can have one of the following integer values:<br>  * -3 - The request has reached the maximum timeout before Google Play responds.<br>  * -2 – Requested feature is not supported by Play Store on the current device.<br>  * -1 – The Play Store service is not connected currently.<br>  *  0 – Success<br>  *  1 – User has cancelled the action<br>  *  2 – Network connection is down<br>  *  4 – Requested product is not available for purchase<br>  *  6 – Fatal error during the API action<br>  *  7 – Failure to purchase since item is already owned<br>  *  8 – Failure to consume since item is not owned<br><br>* `"purchaseToken"` ([String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)) - A reference to the purchase token.|

<br>

**Example:**

This example shows how you'd deal with the callback in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) for an acknowledged product (for an example of when the [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase) function should be called, see the Example for the function [GPBilling_PurchaseSubscription](billingclient#gpbilling_purchasesubscription)):

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case gpb_acknowledge_purchase_response:
        var _response_data = json_parse(async_load[? "response_json"]);
        var _num = -1;
        if (_response_data.responseCode == 0)
        {
            var _sz = array_length(global.CurrentProducts);
            for (var i = 0; i < _sz; ++i)
            {
                if (global.CurrentProducts[i] == "yoyo_noads")
                {
                    global.NoAds = true;
                    _num = i;
                    break;
                }
                // Add further checks for other products here...
            }
            if (_num > -1)
            {
                array_delete(global.CurrentProducts, _num, 1);
                array_delete(global.CurrentTokens, _num, 1);
            }
        }
        else
        {
            // Parse the other response codes here
            // and react appropriately
        }
        break;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_ConsumeProduct

This function will consume a purchase. When you receive a notification that a purchase has been made, it needs to be consumed or acknowledged with the Google servers within 2 days, otherwise it is refunded. Consumable purchases are acknowledged automatically when you call this function, but for non-consumable and subscription purchases, see the function [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase).

The function either returns `gpb_no_error` or `gpb_error_unknown`.

On calling the function initially, it will return one of the constants listed below to inform you of the request status, and if this is `gpb_no_error` then an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) will be triggered where the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map will have the key `"id"` which will correspond to the extension constant `gpb_product_consume_response`. Additionally, the map will have the key `"response_json"` which will be a JSON string that can be converted into a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function.

If you have the `"responseCode"` key, then it can be checked for one of the following integer values:

* -3 – The request has reached the maximum timeout before Google Play responds.
* -2 – Requested feature is not supported by Play Store on the current device.
* -1 – The Play Store service is not connected currently.
*  0 – Success
*  1 – User has cancelled the action
*  2 – Network connection is down
*  4 – Requested product is not available for purchase
*  6 – Fatal error during the API action
*  7 – Failure to purchase since item is already owned
*  8 – Failure to consume since item is not owned

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_ConsumeProduct(purchase_token)
> ```

|Argument|Type|Description|
|----|----|----|
|purchase_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique string token for the purchase being acknowledged.|

<br>

 <br>

<br>

**Returns:**

> [gpb_error_type](billingclient#gpb_error_type)

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The constant `gpb_product_consume_response`.|
|response_json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the following:<br><br>* `responseCode` - One of the following values:<br><br>  * -3 – The request has reached the maximum timeout before Google Play responds.<br>  * -2 – Requested feature is not supported by Play Store on the current device.<br>  * -1 – The Play Store service is not connected currently.<br>  *  0 – Success<br>  *  1 – User has cancelled the action<br>  *  2 – Network connection is down<br>  *  4 – Requested product is not available for purchase<br>  *  6 – Fatal error during the API action<br>  *  7 – Failure to purchase since item is already owned<br>  *  8 – Failure to consume since item is not owned<br><br>* `purchaseToken` ([String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)) - The purchase token string of the consumed product.|

<br>

**Example:**

This example shows how you'd deal with the callback in the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) for a consumed product (for an example of when the [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct) function should be called, see the Example for the function [GPBilling_PurchaseProduct](billingclient#gpbilling_purchaseproduct)):

```gml
var _eventId = async_load[? "id"];
switch (_eventId)
{
    // ...

    case gpb_product_consume_response:
        var _response_data = json_parse(async_load[? "response_json"]);
        var _num = -1;
        if (struct_exists(_response_data, "purchaseToken"))
        {
            for (var i = 0; i < array_length(global.CurrentTokens); ++i)
            {
                if (_response_data.purchaseToken == global.CurrentTokens[i])
                {
                    if (global.CurrentProducts[i] == "yoyo_500gold")
                    {
                        global.Gold += 500;
                        _num = i;
                        break;
                    }
                    // Check any other products here...
                }
            }
            if (_num > -1)
            {
                array_delete(global.CurrentProducts, _num, 1);
                array_delete(global.CurrentTokens, _num, 1);
            }
        }
        else
        {
            // Parse the error response codes here
            // and react appropriately
        }
        break;

    // ...
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetDescription

This function will return the descriptive text as defined on the Google Play Developer Console for the given SKU (product ID) You supply the product ID as a string, and the function will return a string with the description.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetDescription(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetPrice(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetFreeTrialPeriod

This function will return the Trial Period as defined on the Google Play Developer Console for the given SKU (product ID). You supply the product ID as a string, and the function will return a string in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format, for example `"P7D"` which would equate to seven days.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

> [!NOTE]
>
>  This function is only valid for subscriptions which have a trial period configured.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetFreeTrialPeriod(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _period = GPBilling_Sku_GetFreeTrialPeriod(global.IAP_PurchaseID[0]);
var _days = string_digits(_period);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, "Trial Period: " + _days + " days");
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetIconUrl

This function returns the URL for the icon of the given SKU (product ID) as created on the Google Play Developer Console. You supply the product ID as a string, and the function will return a string with the URL. You can then use the [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm) function to retrieve this image (which will trigger an [Image Loaded Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Image_Loaded.htm) and then display it in your game).

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetIconUrl(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

In this example, we first call the function to get the URL of the icon for a product (probably in an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm), after querying the product details):

```gml
var _url = GPBilling_Sku_GetIconUrl(global.IAP_PurchaseID[0]);
iap_sprite = sprite_add(_url, 0, false, false, 0, 0);
```

This will trigger an [Image Loaded Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Image_Loaded.htm) where you can then store the returned image for drawing:

```gml
if (ds_map_find_value(async_load, "id") == iap_sprite)
{
    if (ds_map_find_value(async_load, "status") >= 0)
    {
        sprite_index = iap_sprite;
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetIntroductoryPrice

This function will return the introductory price as defined on the Google Play Developer Console for the given SKU (product ID). You supply the product ID as a string, and the function will return a formatted string with the price that includes the currency sign, for example `"€3.99"`.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

> [!WARNING]
>
>  This function is only valid for subscriptions which have an introductory period configured.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetIntroductoryPrice(sku)
> ```

|Argument|Type|Description|
|----|----|----|
|sku|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetIntroductoryPrice(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetIntroductoryPriceAmountMicros

This function will return the introductory price as defined on the Google Play Developer Console for the given SKU (product ID) in *micros*, where 1,000,000 micros equals one unit of the currency. You supply the product ID as a string, and the function will return an integer value for the price in micros, for example 7990000 (which would be 7.99 in currency).

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

> [!WARNING]
>
>  This function is only valid for subscriptions which have an introductory period configured.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetIntroductoryPriceAmountMicros(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _m = GPBilling_Sku_GetIntroductoryPriceAmountMicros(global.IAP_PurchaseID[0]);
var _c = GPBilling_Sku_GetPriceCurrencyCode(global.IAP_PurchaseID[0]);
var _val = string(_m / 1000000);
var _symbol = "";
switch (_c)
{
    case "GBP": _symbol = "£"; break;
    case "JPY": _symbol = "¥"; break;
    case "EUR": _symbol = "€"; break;
}
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _symbol + _val);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetIntroductoryPriceCycles

This function will return the introductory price cycles as defined on the Google Play Developer Console for the given SKU (product ID). You supply the product ID as a string, and the function will return a string of the value for the number of billing cycles that the user will pay the introductory price for, for example `"3"`.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

> [!WARNING]
>
>  This function is only valid for subscriptions which have an introductory period configured.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetIntroductoryPriceCycles(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetIntroductoryPrice(global.IAP_PurchaseID[0]);
var _cycles = GPBilling_Sku_GetIntroductoryPriceCycles(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
draw_text(x, y + 80, "for " + _cycles + " months");
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetIntroductoryPricePeriod

This function will return the introductory price period as defined on the Google Play Developer Console for the given SKU (product ID). You supply the product ID as a string, and the function will return a string in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format, for example `"P7D"` would equate to seven days.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

> [!WARNING]
>
>  This function is only valid for subscriptions which have an introductory period configured.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetIntroductoryPricePeriod(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _period = GPBilling_Sku_GetIntroductoryPricePeriod(global.IAP_PurchaseID[0]);
var _days = string_digits(_period);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, "Offer Lasts For " + _days + " days!");
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetOriginalJson

This function will return the original JSON corresponding to the given SKU (product ID), containing all the details about the product. You supply the product ID as a string, and the function will return a JSON string that can be decoded into a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function. The struct's contents will correspond to the details listed in the Google Billing documentation (see the Android developer documentation on [SkuDetails](https://developer.android.com/reference/com/android/billingclient/api/SkuDetails.html) for more information).

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetOriginalJson(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code can be called after querying a product to retrieve all the information about it without calling the individual SKU functions:

```gml
var _json = GPBilling_Sku_GetOriginalJson(global.IAP_PurchaseID[0]);
var _data = json_parse(_json);
global.IAP_PurchaseData[0, 0] = _data.price;
global.IAP_PurchaseData[0, 1] = _data.title;
global.IAP_PurchaseData[0, 2] = _data.description;
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetOriginalPrice

This function will return the original price as defined on the Google Play Developer Console for the given SKU (product ID), where the original price is the price of the item before any applicable sales have been applied. You supply the product ID as a string, and the function will return a formatted string with the price that includes the currency sign, for example `"€3.99"`.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetOriginalPrice(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetOriginalPrice(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetOriginalPriceAmountMicros

This function will return the original price as defined on the Google Play Developer Console for the given SKU (product ID) in micros, where 1,000,000 micros equals one unit of the currency. The original price is defined as the price of the item before any applicable sales have been applied, and the value represents the localised, rounded price for a particular currency. You supply the product ID as a string, and the function will return an integer value for the price in micros, for example 7990000 (which would be 7.99 in currency).

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetOriginalPriceAmountMicros(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _m = GPBilling_Sku_GetOriginalPriceAmountMicros(global.IAP_PurchaseID[0]);
var _c = GPBilling_Sku_GetPriceCurrencyCode(global.IAP_PurchaseID[0]);
var _val = string(_m / 1000000);
var _symbol = "";
switch (_c)
{
    case "GBP": _symbol = "£"; break;
    case "JPY": _symbol = "¥"; break;
    case "EUR": _symbol = "€"; break;
}
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _symbol + _val);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetPrice

This function will return the current price as defined on the Google Play Developer Console for the given SKU (product ID). You supply the product ID as a string, and the function will return a formatted string with the price that includes the currency sign, for example `"€3.99"`.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetPrice(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetPrice(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetPriceAmountMicros

This function will return the current price as defined on the Google Play Developer Console for the given SKU (product ID) in micros, where 1,000,000 micros equals one unit of the currency, and the value represents the localized, rounded price for a particular currency. You supply the product ID as a string, and the function will return an integer value for the price in micros, for example 7990000 (which would be 7.99 in currency).

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetPriceAmountMicros(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _m = GPBilling_Sku_GetPriceAmountMicros(global.IAP_PurchaseID[0]);
var _c = GPBilling_Sku_GetPriceCurrencyCode(global.IAP_PurchaseID[0]);
var _val = string(_m / 1000000);
var _symbol = "";
switch (_c)
{
    case "GBP": _symbol = "£"; break;
    case "JPY": _symbol = "¥"; break;
    case "EUR": _symbol = "€"; break;
}
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _symbol + _val);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetPriceCurrencyCode

This function will return the currency code for the given SKU (product ID). You supply the product ID as a string, and the function will return a string in [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217) format, for example `"EUR"` would equate to the Euro currency.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetPriceCurrencyCode(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _m = GPBilling_Sku_GetPriceAmountMicros(global.IAP_PurchaseID[0]);
var _c = GPBilling_Sku_GetPriceCurrencyCode(global.IAP_PurchaseID[0]);
var _val = string(_m / 1000000);
var _symbol = "";
switch (_c)
{
    case "GBP": _symbol = "£"; break;
    case "JPY": _symbol = "¥"; break;
    case "EUR": _symbol = "€"; break;
}
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _symbol + _val);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetSubscriptionPeriod

This function will return the subscription renewal period as defined on the Google Play Developer Console for the given SKU (product ID). You supply the product ID as a string, and the function will return a string in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format, for example `"P7D"` would equate to seven days.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

> [!WARNING]
>
>  This function is only valid for subscription IAPs.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetSubscriptionPeriod(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _period = GPBilling_Sku_GetSubscriptionPeriod(global.IAP_PurchaseID[0]);
var _days = string_digits(_period);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, "Renewal Period: " + _days + " days");
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetTitle

This function will return the title of a given SKU (product ID) as defined on the Google Play Developer Console. You supply the product ID as a string, and the function will return a string with the product title.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetTitle(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetPrice(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Sku_GetType

This function will return the in-app purchase type of a given SKU (product ID) as defined on the Google Play Developer Console. You supply the product ID as a string, and the function will return a constant with the IAP product type.

> [!NOTE]
>
>  This function requires you to have called [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts) or [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions) *first*, but once those have returned their respective Async callbacks, this function can be used anywhere in your game code to retrieve the required information.

<br>

**Syntax:**

> ```gml
> GPBilling_Sku_GetType(product_id)
> ```

|Argument|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique SKU (product ID) of the product.|

<br>

 <br>

<br>

**Returns:**

> [gpb_purchase_skutype](billingclient#gpb_purchase_skutype)

<br>

**Example:**

The following code would be called in the [Draw Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) of an object used to display the information for a given IAP product:

```gml
var _name = GPBilling_Sku_GetTitle(global.IAP_PurchaseID[0]);
var _desc = GPBilling_Sku_GetDescription(global.IAP_PurchaseID[0]);
var _price = GPBilling_Sku_GetPrice(global.IAP_PurchaseID[0]);
draw_set_halign(fa_center);
draw_text(x, y + 32, _name);
draw_text(x, y + 48, _desc);
draw_text(x, y + 64, _price);
if (GPBilling_Sku_GetType(global.IAP_PurchaseID[0]) == gpb_purchase_skutype_subs)
{
    draw_text(x, y + 80, "Subscription!");
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Purchase_GetState

**Google Play Billing Function:** [Purchase.getPurchaseState](https://developer.android.com/reference/com/android/billingclient/api/Purchase#getPurchaseState())

This function can be used to check the current state of a product purchase. You supply the unique purchase token (as a string), and the function will return one of the [gpb_purchase_state](billingclient#gpb_purchase_state) constants to indicate the current state of the purchase.

<br>

**Syntax:**

> ```gml
> GPBilling_Purchase_GetState(purchase_token)
> ```

|Argument|Type|Description|
|----|----|----|
|purchase_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The purchase token for the purchase to check.|

<br>

 <br>

<br>

**Returns:**

> [gpb_purchase_state](billingclient#gpb_purchase_state)

<br>

**Example:**

```gml
if (GPBilling_Purchase_GetState(global.CurrentToken) == gpb_purchase_state_purchased)
{
    sprite_index = spr_IconConsume;
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Purchase_GetSignature

**Google Play Billing Function:** [Purchase.getSignature](https://developer.android.com/reference/com/android/billingclient/api/Purchase#getSignature())

This function will return a string containing the signature of the purchase data that was signed with the private key of the developer. If the function fails, then an empty string `""` will be returned.

<br>

**Syntax:**

> ```gml
> GPBilling_Purchase_GetSignature(purchase_token)
> ```

|Argument|Type|Description|
|----|----|----|
|purchase_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The purchase token for the purchase to check.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
for (var i = 0; i < array_length(global.CurrentTokens); ++i)
{
    var _sig = GPBilling_Purchase_GetSignature(global.CurrentTokens[i]);
    var _json = GPBilling_Purchase_GetOriginalJson(global.CurrentTokens[i]);
    if (GPBilling_Purchase_VerifySignature(_json, _sig))
    {
        GPBilling_ConsumeProduct(global.CurrentTokens[i]);
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Purchase_VerifySignature

This function can be used to verify a purchase before consuming or acknowledging it. You supply a JSON string plus the unique signature for a purchase. You can retrieve these details using the [GPBilling_Purchase_GetSignature](billingclient#gpbilling_purchase_getsignature) and [GPBilling_Purchase_GetOriginalJson](billingclient#gpbilling_purchase_getoriginaljson) functions, and the function will return `true` if the purchase can be verified, or `false` otherwise.

> [!WARNING]
>
>  This form of verification **isn't truly secure** because it requires you to bundle purchase verification logic within your app. This logic becomes compromised if your app is reverse engineered. Instead we recommend that you create your own server to verify any product purchases.

<br>

**Syntax:**

> ```gml
> GPBilling_Purchase_VerifySignature(original_json, signature)
> ```

|Argument|Type|Description|
|----|----|----|
|original_json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The original JSON related to the purchase being verified|
|signature|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique signature used to verify the purchase|

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
for (var i = 0; i < array_length(global.CurrentTokens); ++i)
{
    var _sig = GPBilling_Purchase_GetSignature(global.CurrentTokens[i]);
    var _json = GPBilling_Purchase_GetOriginalJson(global.CurrentTokens[i]);
    if (GPBilling_Purchase_VerifySignature(_json, _sig))
    {
        GPBilling_ConsumeProduct(global.CurrentTokens[i]);
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_Purchase_GetOriginalJson

**Google Play Billing Function:** [Purchase.getOriginalJson(](https://developer.android.com/reference/com/android/billingclient/api/Purchase#getOriginalJson())

This function will return the original JSON string related to a purchase. You supply the unique purchase token (a string) and the function will return a JSON object string that can be decoded into a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm) using the [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) function. This struct will contain all the details about the given purchase. If the function fails, then an empty string `""` will be returned.

<br>

**Syntax:**

> ```gml
> GPBilling_Purchase_GetOriginalJson(purchaseToken)
> ```

|Argument|Type|Description|
|----|----|----|
|purchaseToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The purchase token for the purchase to check.|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

**Example:**

```gml
for (var i = 0; i < array_length(global.CurrentTokens); ++i)
{
    var _sig = GPBilling_Purchase_GetSignature(global.CurrentTokens[i]);
    var _json = GPBilling_Purchase_GetOriginalJson(global.CurrentTokens[i]);
    if (GPBilling_Purchase_VerifySignature(_json, _sig))
    {
        GPBilling_ConsumeProduct(global.CurrentTokens[i]);
    }
}
```

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GPBilling_QueryPurchasesAsync

**Google Play Billing Function:** [queryPurchasesAsync](https://developer.android.com/reference/com/android/billingclient/api/BillingClient#queryPurchasesAsync(com.android.billingclient.api.QueryPurchasesParams,com.android.billingclient.api.PurchasesResponseListener))

This function replaces `GPBilling_QueryPurchases` and works in an asynchronous manner. It is used for querying the purchase state of the different products available for your game. This function should always be called before permitting any in-app purchases, preferably near the startup of the game itself. The function takes a [gpb_purchase_skutype](billingclient#gpb_purchase_skutype) as the `"type"` argument.

This function will generate an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) where the [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map `"id"` key holds the constant `gpb_query_purchase_async`, a `"sku_type"` key that contains the argument provided during the function call, as well as the key `"response_json"`. This key contains a JSON object string, which – when decoded using [json_parse](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_parse.htm) – will be a [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm). This struct will have the key `"success"` - which will be `true` if the query has been successfully processed, and `false` otherwise – as well as the key `"purchases"` (only if `"success"` is true).

* `"success"` – This will be either `true` or `false` depending on whether the purchase query succeeded or not.

* `"purchases"` – This is a JSON array, where each entry corresponds to an object for an individual purchase. This will be an additional key if "success" is `true`.

When the `"purchases"` key exists, this can then be looped through (as shown in the extended example below) to get the individual structs with the product and purchase information.

Purchases that have been made but not consumed will have a `"purchaseState"` of 1 for purchased, while purchases that are in progress but not yet resolved will have a state of 2 for pending.

Keep in mind that any NON-consumable purchases will also have the purchased state (1), as the Google Billing API makes no distinction between consumable and non-consumable and it's up to you to decide when and if a purchase is consumed. However, **all purchases must be *acknowledged* within 2 days of purchase, even if they are not being consumed**. This is done automatically when a consumable is used, however for non-consumables this must be done using the function [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase). If you do not acknowledge a purchase within 2 days, it will be refunded.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm).

<br>

**Syntax:**

> ```gml
> GPBilling_QueryPurchasesAsync(skuType)
> ```

|Argument|Type|Description|
|----|----|----|
|skuType|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The type of product to be queried.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)

|Key|Type|Description|
|----|----|----|
|id|[gpb_event_type](billingclient#gpb_event_type)|The constant `gpb_query_purchase_async`|
|sku_type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The constant `gpb_query_purchase_async`|
|response_json|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A JSON encoded string containing the response data. The response contains the following:<br><br>* `"success"` ([Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)) - Whether the query has been successfully processed.<br>* `"purchases"` - An [Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [purchase](billingclient#purchase) structs.|

<br>

**Example:**

For this example, we would first want to connect to the store, then add products and then query the product status, before checking the purchase state of each product. So, for example, we'd have a [Create Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Object_Events.htm) like this:

```gml
var _init = GPBilling_ConnectToStore();
if (_init == gpb_error_unknown)
{
    show_debug_message("ERROR - Billing API Has Not Connected!");
    alarm[0] = game_get_speed(gamespeed_fps) * 10;
}
```

Assuming the API has correctly requested a store connection, it will trigger an [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) where you can check to see if the API has successfully connected to the Google Play Store or not, and then add each of the products that you want to be available to the user, and then query the product details:

```gml
var _event_id = async_load[? "id"];
switch (_event_id)
{
    case gpb_store_connect:
        GooglePlayBilling_AddProduct(global.IAP_PurchaseID[0]);
        GooglePlayBilling_AddProduct(global.IAP_PurchaseID[1]);
        GPBilling_QueryProducts();
        break;
}
```

The query products function will then trigger another [In-App Purchase Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm), and we can add another case to our switch statement where we can check the state of any purchases from those that we've added, and consume or acknowledge any purchased product as required:

```gml
case gpb_product_data_response:
    var _response_data = json_parse(async_load[? "response_json"]);
    if (_response_data.success)
    {
        GPBilling_QueryPurchasesAsync();
    }
    break;
case gpb_query_purchase_async:
    var _response_data = json_parse(async_load[? "response_json"]);
    if (_response_data.success)
    {
        var _purchases = _response_data.purchases;
        for (var i = 0; i < array_length(_purchases); ++i)
        {
            var _purchase = _purchases[i];
            if (_purchase.purchaseState == 1)
            {
                var _pid = _purchase.productId;
                var _token = _purchase.purchaseToken;
                var _add = false;
                if (_pid == global.IAP_PurchaseID[0])
                {
                    GPBilling_ConsumeProduct(_token);
                    _add = true;
                }
                else if (_pid == global.IAP_PurchaseID[1])
                {
                    if (_purchase.acknowledged == 0)
                    {
                        GPBilling_AcknowledgePurchase(_token);
                        _add = true;
                    }
                }
                if (_add)
                {
                    array_push(global.CurrentTokens, _token);
                    array_push(global.CurrentProduct, _pid);
                }
            }
        }
    }
    break;
```

We store the purchase tokens and product IDs of those products we consume or acknowledge in global arrays. This is done so that we can track the purchases correctly when the consumed or acknowledged response comes back (see the functions [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase) and [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct) for more details).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gpb_event_type

This group of constants represents the possible event types.

These constants are referenced by the following functions:

* [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore)
* [GPBilling_QueryProducts](billingclient#gpbilling_queryproducts)
* [GPBilling_QuerySubscriptions](billingclient#gpbilling_querysubscriptions)
* [GPBilling_PurchaseProduct](billingclient#gpbilling_purchaseproduct)
* [GPBilling_PurchaseSubscription](billingclient#gpbilling_purchasesubscription)
* [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase)
* [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct)
* [GPBilling_QueryPurchasesAsync](billingclient#gpbilling_querypurchasesasync)

<br>

|Member|Description|
|----|----|
|`gpb_iap_receipt`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains data on a purchase request|
|`gpb_purchase_status`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains data on a purchase status|
|`gpb_product_data_response`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a product data response|
|`gpb_store_connect`|The API has connected to the Google Play Store.|
|`gpb_store_connect_failed`|The API has failed to connect to the Google Play Store.|
|`gpb_product_consume_response`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a consume response|
|`gpb_acknowledge_purchase_response`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a purchase response|
|`gpb_subscription_data_response`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a subscriptions query response|
|`gpb_query_purchase_async`|The [async_load](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains an async purchase query response|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gpb_error_type

This set of constants represents the possible error types.

These constants are referenced by the following functions:

* [GPBilling_ConnectToStore](billingclient#gpbilling_connecttostore)
* [GPBilling_GetStatus](billingclient#gpbilling_getstatus)
* [GPBilling_AddProduct](billingclient#gpbilling_addproduct)
* [GPBilling_PurchaseProduct](billingclient#gpbilling_purchaseproduct)
* [GPBilling_PurchaseSubscription](billingclient#gpbilling_purchasesubscription)
* [GPBilling_AcknowledgePurchase](billingclient#gpbilling_acknowledgepurchase)
* [GPBilling_ConsumeProduct](billingclient#gpbilling_consumeproduct)

<br>

|Member|Description|
|----|----|
|`gpb_error_unknown`|An unknown error occurred|
|`gpb_no_error`|The Billing API has been initialised correctly.|
|`gpb_error_not_initialised`|The Billing API has not been initialised before calling this function.|
|`gpb_error_no_skus`|There are no SKUs in the product list or subscription list.|
|`gpb_error_selected_sku_list_empty`|You have tried to purchase a subscription when there is no subscription in the list (although there may be products in the list)|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gpb_purchase_state

**Google Play Billing Constant:** [Purchase.PurchaseState](https://developer.android.com/reference/com/android/billingclient/api/Purchase.PurchaseState)

This set of constants represents the possible states of a purchase.

These constants are referenced by the following functions:

* [GPBilling_Purchase_GetState](billingclient#gpbilling_purchase_getstate)

<br>

|Member|Description|
|----|----|
|`gpb_purchase_state_pending`|The purchase is pending|
|`gpb_purchase_state_purchased`|The purchase is purchased|
|`gpb_purchase_state_unspecified`|The purchase state is unspecified|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# gpb_purchase_skutype

**Google Play Billing Constant:** [BillingClient.ProductType](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.ProductType)

This set of constants represents the possible SKU Types.

These constants are referenced by the following functions:

* [GPBilling_Sku_GetType](billingclient#gpbilling_sku_gettype)

These constants are referenced by the following structs:

* [sku_details](billingclient#sku_details)

<br>

|Member|Description|
|----|----|
|`gpb_purchase_skutype_inapp`|This constant indicates that the product is a consumable purchase.|
|`gpb_purchase_skutype_subs`|This constant indicates that the product is a subscription purchase.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# sku_details

This struct contains details on a single SKU item.

<br>

|Member|Type|Description|
|----|----|----|
|skuDetailsToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This is a unique token created by Google for the details request.|
|productId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU, a string) as listed on the Google Play Console for the game.|
|type|[gpb_purchase_skutype](billingclient#gpb_purchase_skutype)|The SKU type of the product, either `gpb_purchase_skutype_inapp` or` gpb_purchase_skutype_subs`.|
|price|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The *formatted* price of the item, including its currency sign. The price does not include tax.|
|price_amount_micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The price in *micro-units* (an integer), where 1,000,000 micro-units equals one unit of the currency. For example, if the price is `"€7.99"`, then the price in micros is `7990000`. This value represents the localised and rounded price for a particular currency.|
|price_currency_code|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The [ISO 4217](https://www.xe.com/iso4217.php) currency code for the price and original price, as an integer. For example, if the price is specified in British pounds sterling, then the code returned would be `"GBP"`.|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The title of the product as defined in the Google Play Console.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product description as defined in the Google Play Console.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# purchase

**Google Play Billing Class:** [Purchase](https://developer.android.com/reference/com/android/billingclient/api/Purchase)

This struct contains details on a single purchase.

<br>

|Member|Type|Description|
|----|----|----|
|orderId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A unique order identifier for the transaction. This identifier corresponds to the Google Payments order ID.|
|packageName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The application package from which the purchase originated.|
|productId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU).|
|purchaseTime|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time the product was purchased (as an integer). This is in milliseconds since the epoch (Jan 1, 1970).|
|purchaseState|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The state of purchase (an integer). Possible values are: 0. Unspecified State, 1. Purchased, 2. Pending.|
|purchaseToken|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A token that uniquely identifies a purchase for a given item and user pair. This should be used for any server verification.|
|autoRenewing|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Indicates whether the subscription renews automatically (will always be `false` for non-subscription purchases).|
|acknowledged|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The acknowledgement state of the in-app product. Possible values are: 0. Yet to be acknowledged, 1. Acknowledged.|
|quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The quantity of the purchase.|

<br>