<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Init

This function will initialize the Google Play Billing API.

### Changes

This function **will not be called automatically anymore** and must be manually called before any other Billing API functions.

### Syntax

```gml
GPBilling_Init()
```

### Returns

> N/A


### Example

```gml
N/A
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_ConnectToStore

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_ConnectToStore();
```

This function will attempt to connect the Google Play Billing API with the Play store. When you call this function, it will return one the constants listed below to inform you of the status of the connection attempt. This function **must be called before calling any other IAP functions** and the return status should be **gpb_no_error**. This does not, however, mean that the Store is available, only that the connection *attempt* has been successful. Before you can successfully define, query or purchase any products, you must ensure that the connection is valid.

To check the availability of the Play Store, the function will also trigger one of two callbacks in the [**Asynchronous IAP Event**](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) (when the initial returned status is **gpb_no_error**). In this event, the [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map will have the following constants returned for the “**id**” key:

|Constant|Actual Value|Description|
|---|---|---|
|gpb_store_connect|2005|The API has connected to the Google Play store.|
|gpb_store_connect_failed|2006|The API has failed to connect to the Google Play store.|

### Returns

> [Error Type constant](Constants#error-type)

### Example

```gml
GPBilling_ConnectToStore()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_IsStoreConnected

This function will check to see if the Google Play Billing API currently has a connection to the Google Play Store. The function will return true if it has and false if it hasn't. Note that if there is no connection, **you should not permit any further Google Play Billing API function calls** and you could also disable or hide any purchase options for the user in your game UI until connection has been re-established.
In general, you should always call this function and check connectivity before doing any interactions with the Billing API.

### Syntax

```gml
GPBilling_IsStoreConnected()
```

### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_IsStoreConnected()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_GetStatus

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_GetStatus()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_GetStatus()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_AddProduct

This function can be used to add a **consumable** product to the internal product list for purchase. You supply the Product ID (as a string, the same as the product ID on the Google Play Console for the game), and the function will return one of the constants listed below.
For subscription products, you should be using the function [GPBilling_AddSubscription](#gpbilling_addsubscription).
> __:information_source: NOTE__ There is no difference between a consumable and a non-consumable product as far as the API is concerned. So, for non-consumable IAPs – like a “no ads” IAP, for example – you simply don’t call the [GPBilling_ConsumeProduct](#gpbilling_consumeproduct) function on it. However, non-consumables should still be acknowledged using the [GPBilling_AcknowledgePurchase](#gpbilling_acknowledgepurchase) function when purchased.

### Syntax

```gml
GPBilling_AddProduct(product_id);
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) of the IAP product being added.|

### Returns

> [Error Type constant](Constants#error-type)

### Example

```gml
GPBilling_AddProduct(product_id)
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_AddSubscription

This function can be used to add a subscription product to the internal product list for purchase. You supply the Product ID (as a string, the same as the product ID on the Google Play console for the game), and the function will return one of the constants listed below.

For consumable products, you should be using the function [GPBilling_AddProduct](#gpbilling_addproduct).

### Syntax

```gml
GPBilling_AddSubscription(product_id);
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|

### Returns

> [Error Type constant](Constants#error-type)

### Example

```gml
GPBilling_AddSubscription(product_id)
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_QueryProducts

This function can be used to query the state of any consumable products (for subscriptions, please use the function [GPBilling_QuerySubscriptions](#gpbilling_querysubscriptions)). This function will generate an [Asynchronous IAP Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm) where the [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map “**id**” key holds the constant **gpb_product_data_response**, as well as the key “**json_response**”. This key contains a JSON object string, which – when decoded using [json_decode](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/File_Handling/Encoding_And_Hashing/json_decode.htm) – will contain a DS map. This map will have the key “**success**” - which will be true if the query has been successfully processed, and false otherwise – as well as the key “**skuDetails**” (only if “success” is true). The “skuDetails” key will, in turn, hold a DS list ID where each entry into the list contains a DS map ID with the details for each of the activated IAP products.

The DS map for each individual product will contain the following keys:

* “*skuDetailsToken*” – This is a unique token created by Google for the details request.
* “**productId**” – The product ID (SKU, a string) as listed on the Google Play console for the game.
* “**type**” – The IAP type for the product. Will be one of the following constants:

|Constant|Value|Description|
|---|---|---|
|gpb_purchase_skutype_inapp|“inapp”|This constant indicates that the product is a consumable purchase.|
|gpb_purchase_skutype_subs|“subs”|This constant indicates that the product is a subscription purchase.|

* “**price**” – Returns *formatted* price of the item (a string), including its currency sign. The price does not include tax.

* “**price_amount_micros**” – Returns the price in *micro-units* (an integer), where 1,000,000 micro-units equals one unit of the currency. For example, if the price is “€7.99”, then the price in micros is “7990000”. This value represents the localised and rounded price for a particular currency.

* “**price_currency_code**” – Returns the [ISO 4217](https://www.xe.com/iso4217.php) currency code for the price and original price (a string). For example, if the price is specified in British pounds sterling, then the code returned would be “GBP”.

* “**title**” – Returns the title of the product (a string) as defined in the Google Play console.

* **“description**” – Returns the product description (a string) as defined in the Google Play console.

> __:information_source: NOTE__ You should NOT call this function at the same time as the equivalent subscription query, as this may cause the Google API to error. Instead, call one function, and then in the Asynchronous IAP Event callback, call the other function if you need to.

### Syntax

```gml
GPBilling_QueryProducts();
```

### Returns

> N/A


### Example

```gml
GPBilling_QueryProducts()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_QuerySubscriptions

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_QuerySubscriptions()
```




### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_QuerySubscriptions()
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_PurchaseProduct

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_PurchaseProduct(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_PurchaseProduct(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_PurchaseSubscription

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_PurchaseSubscription(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_PurchaseSubscription(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_AcknowledgePurchase

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_AcknowledgePurchase(purchase_token)
```

|Argument|Type|Description|
|---|---|---|
|purchase_token|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_AcknowledgePurchase(purchase_token)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_ConsumeProduct

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_ConsumeProduct(purchase_token)
```

|Argument|Type|Description|
|---|---|---|
|purchase_token|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_ConsumeProduct(purchase_token)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetDescription

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetDescription(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetDescription(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetFreeTrialPeriod

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetFreeTrialPeriod(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetFreeTrialPeriod(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetIconUrl

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetIconUrl(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetIconUrl(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetIntroductoryPrice

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetIntroductoryPrice(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetIntroductoryPrice(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetIntroductoryPriceAmountMicros

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetIntroductoryPriceAmountMicros(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_Sku_GetIntroductoryPriceAmountMicros(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetIntroductoryPriceCycles

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetIntroductoryPriceCycles(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetIntroductoryPriceCycles(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetIntroductoryPricePeriod

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetIntroductoryPricePeriod(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetIntroductoryPricePeriod(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetOriginalJson

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetOriginalJson(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetOriginalJson(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetOriginalPrice

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetOriginalPrice(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetOriginalPrice(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetOriginalPriceAmountMicros

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetOriginalPriceAmountMicros(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetOriginalPriceAmountMicros(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetPrice

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetPrice(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetPrice(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetPriceAmountMicros

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetPriceAmountMicros(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_Sku_GetPriceAmountMicros(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetPriceCurrencyCode

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetPriceCurrencyCode(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetPriceCurrencyCode(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetSubscriptionPeriod

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetSubscriptionPeriod(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetSubscriptionPeriod(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetTitle

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetTitle(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetTitle(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Sku_GetType

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Sku_GetType(product_id)
```

|Argument|Type|Description|
|---|---|---|
|product_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Sku_GetType(product_id)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Purchase_GetState

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Purchase_GetState(purchase_token)
```

|Argument|Type|Description|
|---|---|---|
|purchase_token|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_Purchase_GetState(purchase_token)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Purchase_GetSignature

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Purchase_GetSignature(purchase_token)
```

|Argument|Type|Description|
|---|---|---|
|purchase_token|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Purchase_GetSignature(purchase_token)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Purchase_VerifySignature

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Purchase_VerifySignature(purchase_token)
```

|Argument|Type|Description|
|---|---|---|
|purchase_token|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|
||[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) Description


### Example

```gml
GPBilling_Purchase_VerifySignature(purchase_token)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_Purchase_GetOriginalJson

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_Purchase_GetOriginalJson(purchaseToken)
```

|Argument|Type|Description|
|---|---|---|
|purchaseToken|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_Purchase_GetOriginalJson(purchaseToken)
```

### Replaces

```gml
replaces_this_function()
```

---
<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

## GPBilling_QueryPurchasesAsync

Description of the function and its intended use. Links like this [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm).

This is a single function block that can go on a module page listing several functions.

> __:information_source: NOTE__ A note that can have some text, etc.

### Syntax

```gml
GPBilling_QueryPurchasesAsync(skuType)
```

|Argument|Type|Description|
|---|---|---|
|skuType|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Description|


### Returns

> [String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm) Description


### Example

```gml
GPBilling_QueryPurchasesAsync(skuType)
```

### Replaces

```gml
replaces_this_function()
```

---
