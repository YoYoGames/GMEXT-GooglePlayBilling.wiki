<a id="top"></a>

# **Connection**

This module provides functions for initializing the extension, connecting to the Play Store, and checking availability of billing config/features/programs before using the rest of the API.

## Functions

The following functions are provided to initialize and connect to the Play Store:

* [play_billing_init](connection#play_billing_init)
* [play_billing_start_connection](connection#play_billing_start_connection)
* [play_billing_end_connection](connection#play_billing_end_connection)
* [play_billing_get_connection_state](connection#play_billing_get_connection_state)
* [play_billing_is_ready](connection#play_billing_is_ready)
* [play_billing_get_config_async](connection#play_billing_get_config_async)
* [play_billing_is_alternative_billing_only_available_async](connection#play_billing_is_alternative_billing_only_available_async)
* [play_billing_is_billing_program_available_async](connection#play_billing_is_billing_program_available_async)
* [play_billing_is_feature_supported](connection#play_billing_is_feature_supported)

## Structs

The following structs are used by the connection functions:

* [GooglePlayBillingInitOptions](connection#googleplaybillinginitoptions)
* [GooglePlayBillingResult](connection#googleplaybillingresult)
* [GooglePlayBillingConfig](connection#googleplaybillingconfig)
* [GooglePlayBillingProgramAvailabilityDetails](connection#googleplaybillingprogramavailabilitydetails)
* [GooglePlayBillingChoiceAvailabilityDetails](connection#googleplaybillingchoiceavailabilitydetails)

## Constants

The following constants are used by the connection functions:

* [GooglePlayBillingResponseCode](connection#googleplaybillingresponsecode)
* [GooglePlayBillingPurchasesUpdatedSubResponseCode](connection#googleplaybillingpurchasesupdatedsubresponsecode)
* [GooglePlayBillingConnectionState](connection#googleplaybillingconnectionstate)
* [GooglePlayBillingFeatureType](connection#googleplaybillingfeaturetype)
* [GooglePlayBillingChoiceScreenType](connection#googleplaybillingchoicescreentype)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_init

This function initializes the extension, creating the native `BillingClient` and registering the
purchases-updated listener. It must be called before any other `play_billing_*` function.

The `callback` supplied here is stored and reused for the lifetime of the client: every time a purchase
updates (a new purchase, a subscription renewal/upgrade, etc.) - including purchases started by
[play_billing_launch_billing_flow](products#play_billing_launch_billing_flow) - Google delivers the result through this same callback.

> [!NOTE]
>
>  `callback` fires repeatedly for as long as the client exists, not just once after `play_billing_init` returns. If the current Android activity is unavailable when `play_billing_init` is called, `callback` fires immediately with only the `billing_result` argument (no `purchases` argument).

Calling this function again tears down and replaces any existing `BillingClient` (and its cached
product details), so it should only be called once per app session, typically at startup.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_init(options=undefined, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[GooglePlayBillingInitOptions](connection#googleplaybillinginitoptions)|Options controlling which optional billing capabilities are enabled|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call whenever purchases update|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once for every purchases-updated event, for the lifetime of the client.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of the purchases-updated event|
|purchases|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingPurchase](purchases#googleplaybillingpurchase)|The purchases that were updated; always a real (possibly empty) array|

<br>

**Example:**

```gml
var _options = {
    enable_auto_service_reconnection: true
};

play_billing_init(_options, function(_billing_result, _purchases) {
    if (_billing_result.code != GooglePlayBillingResponseCode.Ok) exit;

    for (var i = 0; i < array_length(_purchases); i++) {
        var _purchase = _purchases[i];
        show_debug_message($"Purchase updated: {_purchase.purchase_token}");
    }
});

play_billing_start_connection(function(_billing_result) {
    show_debug_message($"Connected with code: {_billing_result.code}");
}, function() {
    show_debug_message("Billing service disconnected.");
});
```
This code initializes the extension and connects to the Play Store, listening for purchase updates.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_start_connection

This function establishes the connection between the `BillingClient` created by
[play_billing_init](connection#play_billing_init) and the Google Play Store. It must succeed (`billing_result.code` equal to
`GooglePlayBillingResponseCode.Ok`) before calling any other `play_billing_*` function that requires a
ready client.

A successful connection does not guarantee the Play Store remains reachable - if the connection drops
later, `callback_disconnect` fires and the client must call this function again to reconnect.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_start_connection(callback_start, callback_disconnect)
> ```

|Argument|Type|Description|
|----|----|----|
|callback_start|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the connection attempt finishes|
|callback_disconnect|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call if the billing service disconnects after a successful connection|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) — start

This callback fires once, when the initial connection attempt finishes.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of the connection attempt|

<br>

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) — disconnect

This callback fires with no arguments whenever the billing service disconnects after having connected successfully. Call [play_billing_start_connection](connection#play_billing_start_connection) again to reconnect.

<br>

**Example:**

```gml
play_billing_start_connection(function(_billing_result) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok) {
        show_debug_message("Connected to the Play Store.");
    }
}, function() {
    show_debug_message("Disconnected - will retry.");
    play_billing_start_connection(callback_start, callback_disconnect);
});
```
This code connects to the Play Store and reconnects automatically if the service disconnects.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_end_connection

This function closes the connection to the Play Store and releases the native `BillingClient`
created by [play_billing_init](connection#play_billing_init), clearing any cached product details.

> [!NOTE]
>
>  Call this function when your game shuts down, or before calling [play_billing_init](connection#play_billing_init) again to start a fresh session.

<br>

**Syntax:**

> ```gml
> play_billing_end_connection()
> ```

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
play_billing_end_connection();
```
This code closes the connection to the Play Store.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_get_connection_state

This function returns the current connection state of the `BillingClient`.

<br>

**Syntax:**

> ```gml
> play_billing_get_connection_state()
> ```

<br>

**Returns:**

> [GooglePlayBillingConnectionState](connection#googleplaybillingconnectionstate)

<br>

**Example:**

```gml
if (play_billing_get_connection_state() == GooglePlayBillingConnectionState.Connected) {
    // Safe to query products/purchases
}
```
This code checks whether the client is currently connected before using the API.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_is_ready

This function returns whether the `BillingClient` is ready to accept further requests (equivalent
to `play_billing_get_connection_state() == GooglePlayBillingConnectionState.Connected`, but cheaper to check).

<br>

**Syntax:**

> ```gml
> play_billing_is_ready()
> ```

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (!play_billing_is_ready()) exit;
play_billing_query_purchases_async(GooglePlayBillingProductType.InApp, false, callback);
```
This code exits early if the client is not ready before querying purchases.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_get_config_async

This function requests Play billing configuration data - currently the user's Play Store country
as an ISO 3166-1 alpha-2 code, useful for showing localized pricing before a product query completes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_get_config_async(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the request finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the request finishes.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of the request|
|config|[GooglePlayBillingConfig](connection#googleplaybillingconfig)|The billing config; absent if Google didn't deliver one, including on failure|

<br>

**Example:**

```gml
play_billing_get_config_async(function(_billing_result, _config) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok && !is_undefined(_config)) {
        show_debug_message($"Store country: {_config.country_code}");
    }
});
```
This code requests the billing config and shows the user's store country.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_is_alternative_billing_only_available_async

This function checks whether the alternative-billing-only program (letting the user pay through a
developer-managed payment system with no Google Play billing option at all) is available for the current
user and app.

> [!NOTE]
>
>  The `GooglePlayBillingInitOptions.enable_alternative_billing_only` option must have been enabled in [play_billing_init](connection#play_billing_init) for this program to be usable.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_is_alternative_billing_only_available_async(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the check finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the availability check finishes.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of the availability check|

<br>

**Example:**

```gml
play_billing_is_alternative_billing_only_available_async(function(_billing_result) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok) {
        show_debug_message("Alternative billing only is available.");
    }
});
```
This code checks whether the alternative-billing-only program is available.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_is_billing_program_available_async

This function checks whether the given billing program (see [GooglePlayBillingProgram](billing_programs#googleplaybillingprogram))
is available for the current user and app.

> [!NOTE]
>
>  The corresponding `GooglePlayBillingInitOptions.enable_*` option must have been enabled in [play_billing_init](connection#play_billing_init) for the program to be usable.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_is_billing_program_available_async(program, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|program|[GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)|The billing program to check|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the check finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the availability check finishes.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of the availability check|
|availability_details|[GooglePlayBillingProgramAvailabilityDetails](connection#googleplaybillingprogramavailabilitydetails)|Details about the program's availability; absent only when the request never reached Google (e.g. the client is not ready)|

<br>

**Example:**

```gml
play_billing_is_billing_program_available_async(GooglePlayBillingProgram.BillingChoice, function(_billing_result, _availability_details) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok && !is_undefined(_availability_details)) {
        show_debug_message($"Billing Choice available: {_availability_details.billing_program}");
    }
});
```
This code checks whether the Billing Choice program is available.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_is_feature_supported

This function synchronously checks whether the given feature (see [GooglePlayBillingFeatureType](connection#googleplaybillingfeaturetype)) is supported by the Play Store on the current device.

<br>

**Syntax:**

> ```gml
> play_billing_is_feature_supported(feature)
> ```

|Argument|Type|Description|
|----|----|----|
|feature|[GooglePlayBillingFeatureType](connection#googleplaybillingfeaturetype)|The feature to check|

<br>

**Returns:**

> [GooglePlayBillingResult](connection#googleplaybillingresult)

<br>

**Example:**

```gml
var _result = play_billing_is_feature_supported(GooglePlayBillingFeatureType.InAppMessaging);
if (_result.code == GooglePlayBillingResponseCode.Ok) {
    show_debug_message("In-app messaging is supported.");
}
```
This code checks whether in-app messaging is supported on the current device.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingResponseCode

This enumeration contains the response codes returned by the Play Billing Library, delivered as [GooglePlayBillingResult](connection#googleplaybillingresult)'s `code` member.

These constants are referenced by the following structs:

* [GooglePlayBillingResult](connection#googleplaybillingresult)

<br>

|Member|Description|
|----|----|
|`ServiceTimeout`|The request reached the maximum timeout before Google Play responded. Deprecated by Google; modern clients receive `ServiceUnavailable` instead.|
|`FeatureNotSupported`|The requested feature is not supported by the Play Store on the current device.|
|`ServiceDisconnected`|The app is not currently connected to the Play Store service.|
|`Ok`|Success.|
|`UserCanceled`|The user pressed back or canceled a dialog.|
|`ServiceUnavailable`|The network connection is down.|
|`BillingUnavailable`|This billing API version is not supported for the type requested.|
|`ItemUnavailable`|The requested product is not available for purchase.|
|`DeveloperError`|Invalid arguments were provided to the API, or the app is not correctly configured for billing in the Play Console.|
|`Error`|A fatal error occurred during the API action.|
|`ItemAlreadyOwned`|The purchase failed because the item is already owned.|
|`ItemNotOwned`|The consume/acknowledge failed because the item is not owned.|
|`NetworkError`|A network error occurred during the operation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingPurchasesUpdatedSubResponseCode

This enumeration contains additional detail delivered alongside [GooglePlayBillingResponseCode](connection#googleplaybillingresponsecode) when a purchase update (see [play_billing_init](connection#play_billing_init)) doesn't succeed.

These constants are referenced by the following structs:

* [GooglePlayBillingResult](connection#googleplaybillingresult)

<br>

|Member|Description|
|----|----|
|`None`|No additional detail is available.|
|`PaymentDeclinedDueToInsufficientFunds`|The purchase failed because the user's payment method has insufficient funds.|
|`UserIneligible`|The user is not eligible for the requested product or offer.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingConnectionState

This enumeration contains the connection states returned by [play_billing_get_connection_state](connection#play_billing_get_connection_state).

These constants are referenced by the following functions:

* [play_billing_get_connection_state](connection#play_billing_get_connection_state)

<br>

|Member|Description|
|----|----|
|`Disconnected`|The client is not connected to the Play Store service.|
|`Connecting`|The client is currently connecting to the Play Store service.|
|`Connected`|The client is connected to the Play Store service and ready for requests.|
|`Closed`|The client has been closed via [play_billing_end_connection](connection#play_billing_end_connection) and must not be used again.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingFeatureType

This enumeration contains the features that can be queried with [play_billing_is_feature_supported](connection#play_billing_is_feature_supported).

These constants are referenced by the following functions:

* [play_billing_is_feature_supported](connection#play_billing_is_feature_supported)

<br>

|Member|Description|
|----|----|
|`AlternativeBillingOnly`|Alternative billing with no Google Play billing option.|
|`BillingConfig`|Play billing configuration data (see [play_billing_get_config_async](connection#play_billing_get_config_async)).|
|`ExternalOffer`|The external offer billing program.|
|`IncludeSuspendedSubscriptions`|Purchase/query support for suspended subscriptions.|
|`InAppMessaging`|In-app messaging (see [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)).|
|`PriceChangeConfirmation`|Launching a price-change confirmation flow.|
|`ProductDetails`|Product details queries (see [play_billing_query_product_details_async](products#play_billing_query_product_details_async)).|
|`Subscriptions`|Subscription products.|
|`SubscriptionsUpdate`|Subscription replacement (upgrade/downgrade).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingChoiceScreenType

This enumeration describes who renders the Billing Choice screen, as delivered in [GooglePlayBillingChoiceAvailabilityDetails](connection#googleplaybillingchoiceavailabilitydetails).

These constants are referenced by the following structs:

* [GooglePlayBillingChoiceAvailabilityDetails](connection#googleplaybillingchoiceavailabilitydetails)

<br>

|Member|Description|
|----|----|
|`Unspecified`|No choice screen type was specified.|
|`DeveloperRendered`|The app itself renders the billing choice screen.|
|`GoogleRendered`|The Play Store renders the billing choice screen.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingInitOptions

This struct configures optional capabilities enabled when creating the `BillingClient` in
[play_billing_init](connection#play_billing_init). Every member defaults to `false` when omitted, including when the whole
struct itself is omitted.

This struct is referenced by the following functions:

* [play_billing_init](connection#play_billing_init)

<br>

|Member|Type|Description|
|----|----|----|
|enable_auto_service_reconnection|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the client automatically attempts to reconnect after an unexpected disconnection|
|enable_prepaid_plans|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether pending transactions are enabled for prepaid subscription plans|
|enable_alternative_billing_only|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the alternative-billing-only program is enabled (see [play_billing_is_alternative_billing_only_available_async](connection#play_billing_is_alternative_billing_only_available_async))|
|enable_external_content_link|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the external content link billing program is enabled (see [GooglePlayBillingProgram](billing_programs#googleplaybillingprogram))|
|enable_external_offer|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the external offer billing program is enabled|
|enable_external_payments|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the external payments billing program is enabled|
|enable_billing_choice|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the Billing Choice program is enabled|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingResult

This struct is the outcome of virtually every `play_billing_*` operation - both the immediate
return value of the synchronous functions and the first argument delivered to every asynchronous
callback.

This struct is referenced by the following functions:

* [play_billing_create_alternative_billing_only_reporting_details_async](billing_programs#play_billing_create_alternative_billing_only_reporting_details_async)
* [play_billing_create_billing_program_reporting_details_async](billing_programs#play_billing_create_billing_program_reporting_details_async)
* [play_billing_show_billing_program_information_dialog](billing_programs#play_billing_show_billing_program_information_dialog)
* [play_billing_show_alternative_billing_only_information_dialog](billing_programs#play_billing_show_alternative_billing_only_information_dialog)
* [play_billing_launch_external_link](billing_programs#play_billing_launch_external_link)
* [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)
* [play_billing_get_billing_choice_info_async](billing_programs#play_billing_get_billing_choice_info_async)
* [play_billing_init](connection#play_billing_init)
* [play_billing_start_connection](connection#play_billing_start_connection)
* [play_billing_get_config_async](connection#play_billing_get_config_async)
* [play_billing_is_alternative_billing_only_available_async](connection#play_billing_is_alternative_billing_only_available_async)
* [play_billing_is_billing_program_available_async](connection#play_billing_is_billing_program_available_async)
* [play_billing_is_feature_supported](connection#play_billing_is_feature_supported)
* [play_billing_query_product_details_async](products#play_billing_query_product_details_async)
* [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow)
* [play_billing_query_purchases_async](purchases#play_billing_query_purchases_async)
* [play_billing_acknowledge_purchase](purchases#play_billing_acknowledge_purchase)
* [play_billing_consume_async](purchases#play_billing_consume_async)

<br>

|Member|Type|Description|
|----|----|----|
|code|[GooglePlayBillingResponseCode](connection#googleplaybillingresponsecode)|The response code for the operation|
|message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A human-readable debug message; only meaningful when troubleshooting a non-`Ok` `code`|
|sub_response_code|[GooglePlayBillingPurchasesUpdatedSubResponseCode](connection#googleplaybillingpurchasesupdatedsubresponsecode)|Additional detail; only meaningful when this result comes from the purchases-updated callback registered in [play_billing_init](connection#play_billing_init), otherwise generally `None`|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingConfig

This struct is delivered by [play_billing_get_config_async](connection#play_billing_get_config_async).

This struct is referenced by the following functions:

* [play_billing_get_config_async](connection#play_billing_get_config_async)

<br>

|Member|Type|Description|
|----|----|----|
|country_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's Play Store country, as an ISO 3166-1 alpha-2 code|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingChoiceAvailabilityDetails

This struct is nested inside [GooglePlayBillingProgramAvailabilityDetails](connection#googleplaybillingprogramavailabilitydetails) when checking the Billing Choice program.

This struct is referenced by the following structs:

* [GooglePlayBillingProgramAvailabilityDetails](connection#googleplaybillingprogramavailabilitydetails)

<br>

|Member|Type|Description|
|----|----|----|
|choice_screen_type|[GooglePlayBillingChoiceScreenType](connection#googleplaybillingchoicescreentype)|Who renders the billing choice screen|
|external_link_available|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether an external-link option is available on the choice screen|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProgramAvailabilityDetails

This struct is delivered by [play_billing_is_billing_program_available_async](connection#play_billing_is_billing_program_available_async).

This struct is referenced by the following functions:

* [play_billing_is_billing_program_available_async](connection#play_billing_is_billing_program_available_async)

<br>

|Member|Type|Description|
|----|----|----|
|billing_program|[GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)|The billing program the availability details describe|
|billing_choice_details|[GooglePlayBillingChoiceAvailabilityDetails](connection#googleplaybillingchoiceavailabilitydetails)|Present only when `billing_program` is `GooglePlayBillingProgram.BillingChoice`|

<br>


---
