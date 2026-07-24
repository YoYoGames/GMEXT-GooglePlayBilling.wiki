<a id="top"></a>

# **Billing Programs**

This module provides functions for alternative/external billing programs, the Billing Choice program, and in-app messages.

## Functions

The following functions are provided to work with billing programs and in-app messages:

* [play_billing_create_alternative_billing_only_reporting_details_async](billing_programs#play_billing_create_alternative_billing_only_reporting_details_async)
* [play_billing_create_billing_program_reporting_details_async](billing_programs#play_billing_create_billing_program_reporting_details_async)
* [play_billing_show_billing_program_information_dialog](billing_programs#play_billing_show_billing_program_information_dialog)
* [play_billing_show_alternative_billing_only_information_dialog](billing_programs#play_billing_show_alternative_billing_only_information_dialog)
* [play_billing_launch_external_link](billing_programs#play_billing_launch_external_link)
* [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)
* [play_billing_get_billing_choice_info_async](billing_programs#play_billing_get_billing_choice_info_async)

## Structs

The following structs are used by the billing program functions:

* [GooglePlayBillingReportingDetails](billing_programs#googleplaybillingreportingdetails)
* [GooglePlayBillingExternalLinkLaunchOptions](billing_programs#googleplaybillingexternallinklaunchoptions)
* [GooglePlayBillingInAppMessageOptions](billing_programs#googleplaybillinginappmessageoptions)
* [GooglePlayBillingInAppMessageResult](billing_programs#googleplaybillinginappmessageresult)
* [GooglePlayBillingChoiceInfo](billing_programs#googleplaybillingchoiceinfo)

## Constants

The following constants are used by the billing program functions:

* [GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)
* [GooglePlayBillingInAppMessageResponseCode](billing_programs#googleplaybillinginappmessageresponsecode)
* [GooglePlayBillingInAppMessageCategory](billing_programs#googleplaybillinginappmessagecategory)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_create_alternative_billing_only_reporting_details_async

This function creates the reporting details required to report a transaction made through the
alternative-billing-only program (see [GooglePlayBillingFeatureType](connection#googleplaybillingfeaturetype)'s
`AlternativeBillingOnly`) back to Google, as required by Google Play policy.

> [!NOTE]
>
>  `GooglePlayBillingInitOptions.enable_alternative_billing_only` must have been enabled in [play_billing_init](connection#play_billing_init).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_create_alternative_billing_only_reporting_details_async(callback)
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
|reporting_details|[GooglePlayBillingReportingDetails](billing_programs#googleplaybillingreportingdetails)|The reporting details to report to Google; absent on failure|

<br>

**Example:**

```gml
play_billing_create_alternative_billing_only_reporting_details_async(function(_billing_result, _reporting_details) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok && !is_undefined(_reporting_details)) {
        show_debug_message($"Report token: {_reporting_details.external_transaction_token}");
    }
});
```
This code creates the reporting details for an alternative-billing-only transaction.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_create_billing_program_reporting_details_async

This function creates the reporting details required to report a transaction made through the
given billing program back to Google, as required by Google Play policy. This replaces the deprecated
`createExternalOfferReportingDetailsAsync` API.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_create_billing_program_reporting_details_async(program, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|program|[GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)|The billing program the transaction was made through|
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
|reporting_details|[GooglePlayBillingReportingDetails](billing_programs#googleplaybillingreportingdetails)|The reporting details to report to Google; absent on failure|

<br>

**Example:**

```gml
play_billing_create_billing_program_reporting_details_async(GooglePlayBillingProgram.ExternalOffer, function(_billing_result, _reporting_details) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok && !is_undefined(_reporting_details)) {
        show_debug_message($"Report token: {_reporting_details.external_transaction_token}");
    }
});
```
This code creates the reporting details for a transaction made through the external offer program.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_show_billing_program_information_dialog

This function launches the Play Store system UI to show the user informational details about the
given billing program before they use it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_show_billing_program_information_dialog(program, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|program|[GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)|The billing program to show information about|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the dialog is dismissed|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the dialog is dismissed.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of showing the dialog|

<br>

**Example:**

```gml
play_billing_show_billing_program_information_dialog(GooglePlayBillingProgram.ExternalOffer, function(_billing_result) {
    show_debug_message($"Information dialog dismissed with code: {_billing_result.code}");
});
```
This code shows the informational dialog for the external offer program.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_show_alternative_billing_only_information_dialog

This function launches the Play Store system UI to show the user informational details about the
alternative-billing-only program before they use it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_show_alternative_billing_only_information_dialog(callback)
> ```

|Argument|Type|Description|
|----|----|----|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the dialog is dismissed|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the dialog is dismissed.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of showing the dialog|

<br>

**Example:**

```gml
play_billing_show_alternative_billing_only_information_dialog(function(_billing_result) {
    show_debug_message($"Information dialog dismissed with code: {_billing_result.code}");
});
```
This code shows the informational dialog for the alternative-billing-only program.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_launch_external_link

This function launches the external link associated with the given billing program (e.g. a link
to a website where the user can complete a purchase outside the app), if one is configured for the app.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_launch_external_link(options, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[GooglePlayBillingExternalLinkLaunchOptions](billing_programs#googleplaybillingexternallinklaunchoptions)|The billing program whose external link should be launched|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the flow completes or is dismissed|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the flow completes or is dismissed.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of launching the external link|

<br>

**Example:**

```gml
play_billing_launch_external_link({ billing_program: GooglePlayBillingProgram.ExternalContentLink }, function(_billing_result) {
    show_debug_message($"External link flow finished with code: {_billing_result.code}");
});
```
This code launches the external content link associated with the app.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_show_in_app_messages

This function shows any pending Play Store in-app messages to the user (e.g. a message about a
declined subscription renewal payment). Call this regularly, such as when your game resumes.

This function returns the *immediate* result of requesting the messages; the outcome of the message
flow itself (once the user has seen and dismissed any messages) is delivered separately through
`callback`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_show_in_app_messages(options=undefined, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|options|[GooglePlayBillingInAppMessageOptions](billing_programs#googleplaybillinginappmessageoptions)|The message categories to show; when omitted, all categories are shown|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the message flow finishes|

<br>

**Returns:**

> [GooglePlayBillingResult](connection#googleplaybillingresult)

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the in-app message flow finishes.

|Key|Type|Description|
|----|----|----|
|in_app_message_result|[GooglePlayBillingInAppMessageResult](billing_programs#googleplaybillinginappmessageresult)|The result of the message flow|

<br>

**Example:**

```gml
var _result = play_billing_show_in_app_messages(undefined, function(_in_app_message_result) {
    if (_in_app_message_result.response_code == GooglePlayBillingInAppMessageResponseCode.SubscriptionStatusUpdated) {
        // Re-query purchases/entitlements here.
    }
});
```
This code shows any pending in-app messages and re-queries entitlements if the user's subscription status changed.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_get_billing_choice_info_async

This function requests information about the Billing Choice program for display to the user,
such as loyalty program details, before they choose a billing option.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_get_billing_choice_info_async(callback)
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
|choice_info|[GooglePlayBillingChoiceInfo](billing_programs#googleplaybillingchoiceinfo)|The Billing Choice information; absent on failure|

<br>

**Example:**

```gml
play_billing_get_billing_choice_info_async(function(_billing_result, _choice_info) {
    if (_billing_result.code == GooglePlayBillingResponseCode.Ok && !is_undefined(_choice_info)) {
        show_debug_message($"Loyalty info: {_choice_info.loyalty_info}");
    }
});
```
This code requests Billing Choice information and shows any loyalty program details.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProgram

This enumeration contains the billing programs supported by [play_billing_init](connection#play_billing_init)'s `GooglePlayBillingInitOptions`.

These constants are referenced by the following functions:

* [play_billing_create_billing_program_reporting_details_async](billing_programs#play_billing_create_billing_program_reporting_details_async)
* [play_billing_show_billing_program_information_dialog](billing_programs#play_billing_show_billing_program_information_dialog)
* [play_billing_is_billing_program_available_async](connection#play_billing_is_billing_program_available_async)

These constants are referenced by the following structs:

* [GooglePlayBillingReportingDetails](billing_programs#googleplaybillingreportingdetails)
* [GooglePlayBillingExternalLinkLaunchOptions](billing_programs#googleplaybillingexternallinklaunchoptions)
* [GooglePlayBillingProgramAvailabilityDetails](connection#googleplaybillingprogramavailabilitydetails)

<br>

|Member|Description|
|----|----|
|`Unspecified`|No billing program specified.|
|`ExternalContentLink`|The external content link program, letting users be redirected outside the app to purchase content.|
|`ExternalOffer`|The external offer program.|
|`ExternalPayments`|The external payments program.|
|`BillingChoice`|The Billing Choice program, letting the user pick between Google Play billing and an alternative billing system at purchase time.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingInAppMessageResponseCode

This enumeration contains the outcomes of [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)'s message flow, delivered as [GooglePlayBillingInAppMessageResult](billing_programs#googleplaybillinginappmessageresult)'s `response_code`.

These constants are referenced by the following structs:

* [GooglePlayBillingInAppMessageResult](billing_programs#googleplaybillinginappmessageresult)

<br>

|Member|Description|
|----|----|
|`NoActionNeeded`|The message flow finished without changing the user's entitlements; no action is needed.|
|`SubscriptionStatusUpdated`|The user's subscription status changed as a result of the message flow; re-query purchases/entitlements.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingInAppMessageCategory

This enumeration contains the in-app message categories that can be requested with [GooglePlayBillingInAppMessageOptions](billing_programs#googleplaybillinginappmessageoptions).

These constants are referenced by the following structs:

* [GooglePlayBillingInAppMessageOptions](billing_programs#googleplaybillinginappmessageoptions)

<br>

|Member|Description|
|----|----|
|`Unknown`|The message category could not be determined.|
|`SubscriptionUpdate`|Messages about a subscription status change (e.g. a declined renewal payment).|
|`PriceChange`|Messages about an upcoming subscription price change.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingReportingDetails

This struct is delivered by [play_billing_create_alternative_billing_only_reporting_details_async](billing_programs#play_billing_create_alternative_billing_only_reporting_details_async) and [play_billing_create_billing_program_reporting_details_async](billing_programs#play_billing_create_billing_program_reporting_details_async), and must be reported to Google as required by Google Play policy.

This struct is referenced by the following functions:

* [play_billing_create_alternative_billing_only_reporting_details_async](billing_programs#play_billing_create_alternative_billing_only_reporting_details_async)
* [play_billing_create_billing_program_reporting_details_async](billing_programs#play_billing_create_billing_program_reporting_details_async)

<br>

|Member|Type|Description|
|----|----|----|
|billing_program|[GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)|The billing program the transaction was made through; absent on the alternative-billing-only reporting path, which has no billing program of its own|
|external_transaction_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The token identifying the transaction to report to Google|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingExternalLinkLaunchOptions

This struct configures [play_billing_launch_external_link](billing_programs#play_billing_launch_external_link).

This struct is referenced by the following functions:

* [play_billing_launch_external_link](billing_programs#play_billing_launch_external_link)

<br>

|Member|Type|Description|
|----|----|----|
|billing_program|[GooglePlayBillingProgram](billing_programs#googleplaybillingprogram)|The billing program whose external link should be launched|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingInAppMessageOptions

This struct configures [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages).

This struct is referenced by the following functions:

* [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)

<br>

|Member|Type|Description|
|----|----|----|
|categories|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingInAppMessageCategory](billing_programs#googleplaybillinginappmessagecategory)|The message categories to show; an empty array shows no messages|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingInAppMessageResult

This struct is delivered by [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)'s callback once the in-app message flow finishes. It uses its own response-code system, unrelated to [GooglePlayBillingResponseCode](connection#googleplaybillingresponsecode).

This struct is referenced by the following functions:

* [play_billing_show_in_app_messages](billing_programs#play_billing_show_in_app_messages)

<br>

|Member|Type|Description|
|----|----|----|
|response_code|[GooglePlayBillingInAppMessageResponseCode](billing_programs#googleplaybillinginappmessageresponsecode)|The outcome of the message flow|
|purchase_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The purchase token affected by the message flow, if any|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingChoiceInfo

This struct is delivered by [play_billing_get_billing_choice_info_async](billing_programs#play_billing_get_billing_choice_info_async).

This struct is referenced by the following functions:

* [play_billing_get_billing_choice_info_async](billing_programs#play_billing_get_billing_choice_info_async)

<br>

|Member|Type|Description|
|----|----|----|
|billing_choice_image_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL of an image to display for the Billing Choice program, if configured|
|loyalty_info|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Loyalty program information to display to the user, if configured|

<br>


---
