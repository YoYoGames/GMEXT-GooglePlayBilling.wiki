<a id="top"></a>

# **Products**

This module provides functions for querying product/subscription details and launching the Play Store purchase UI.

## Functions

The following functions are provided to query products and launch the billing flow:

* [play_billing_query_product_details_async](products#play_billing_query_product_details_async)
* [play_billing_clear_products](products#play_billing_clear_products)
* [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow)

## Structs

The following structs are used by the product functions:

* [GooglePlayBillingProductInput](products#googleplaybillingproductinput)
* [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)
* [GooglePlayBillingUnfetchedProduct](products#googleplaybillingunfetchedproduct)
* [GooglePlayBillingProductDetailsQueryResult](products#googleplaybillingproductdetailsqueryresult)
* [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)
* [GooglePlayBillingRentalDetails](products#googleplaybillingrentaldetails)
* [GooglePlayBillingPreorderDetails](products#googleplaybillingpreorderdetails)
* [GooglePlayBillingDiscountAmount](products#googleplaybillingdiscountamount)
* [GooglePlayBillingDiscountDisplayInfo](products#googleplaybillingdiscountdisplayinfo)
* [GooglePlayBillingLimitedQuantityInfo](products#googleplaybillinglimitedquantityinfo)
* [GooglePlayBillingValidTimeWindow](products#googleplaybillingvalidtimewindow)
* [GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails)
* [GooglePlayBillingPricingPhase](products#googleplaybillingpricingphase)
* [GooglePlayBillingInstallmentPlanDetails](products#googleplaybillinginstallmentplandetails)
* [GooglePlayBillingSubscriptionUpdateParams](products#googleplaybillingsubscriptionupdateparams)
* [GooglePlayBillingProductDetailsParams](products#googleplaybillingproductdetailsparams)
* [GooglePlayBillingFlowOptions](products#googleplaybillingflowoptions)

## Constants

The following constants are used by the product functions:

* [GooglePlayBillingProductType](products#googleplaybillingproducttype)
* [GooglePlayBillingSubscriptionReplacementMode](products#googleplaybillingsubscriptionreplacementmode)
* [GooglePlayBillingRecurrenceMode](products#googleplaybillingrecurrencemode)
* [GooglePlayBillingUnfetchedProductStatus](products#googleplaybillingunfetchedproductstatus)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_query_product_details_async

This function queries the Play Store for the details of one or more products, caching the native
`ProductDetails` for each product found so it can later be used by
[play_billing_launch_billing_flow](products#play_billing_launch_billing_flow).

> [!NOTE]
>
>  Successful results are merged into the existing cache rather than replacing it, so you can query in-app products and subscriptions separately (or in multiple batches) without losing earlier results.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> play_billing_query_product_details_async(products, callback)
> ```

|Argument|Type|Description|
|----|----|----|
|products|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingProductInput](products#googleplaybillingproductinput)|The products to query|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The function to call once the query finishes|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

This callback fires once, when the query finishes.

|Key|Type|Description|
|----|----|----|
|billing_result|[GooglePlayBillingResult](connection#googleplaybillingresult)|The result of the query|
|query_result|[GooglePlayBillingProductDetailsQueryResult](products#googleplaybillingproductdetailsqueryresult)|The products that were found and any that could not be fetched; always present, with empty arrays on failure|

<br>

**Example:**

```gml
var _products = [
    { product_id: "single_time_purchase", product_type: GooglePlayBillingProductType.InApp },
    { product_id: "premium_subscription", product_type: GooglePlayBillingProductType.Subscription }
];

play_billing_query_product_details_async(_products, function(_billing_result, _query_result) {
    if (_billing_result.code != GooglePlayBillingResponseCode.Ok) exit;

    for (var i = 0; i < array_length(_query_result.products); i++) {
        var _product = _query_result.products[i];
        show_debug_message($"{_product.title}: {_product.product_id}");
    }
});
```
This code queries a one-time product and a subscription, then logs the title of every product found.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_clear_products

This function clears the native `ProductDetails` cache populated by
[play_billing_query_product_details_async](products#play_billing_query_product_details_async). Products must be queried again before they can be
used with [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow).

<br>

**Syntax:**

> ```gml
> play_billing_clear_products()
> ```

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
play_billing_clear_products();
```
This code clears the cached product details.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# play_billing_launch_billing_flow

This function launches the Play Store purchase UI for one or more products previously cached by
[play_billing_query_product_details_async](products#play_billing_query_product_details_async). It supports a single purchase, a bundle of
multiple one-time products, or a subscription with add-ons, and can replace (upgrade/downgrade) an
existing subscription in the same flow.

This function only returns the *immediate* result of launching the flow. The actual purchase result
(success, cancellation, etc.) is delivered later through the callback registered in
[play_billing_init](connection#play_billing_init), exactly like any other purchase update.

> [!NOTE]
>
>  Each product in `items` must already be present in the cache populated by [play_billing_query_product_details_async](products#play_billing_query_product_details_async); otherwise this function fails with `GooglePlayBillingResponseCode.DeveloperError` before reaching Google.

<br>

**Syntax:**

> ```gml
> play_billing_launch_billing_flow(items, options=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|items|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingProductDetailsParams](products#googleplaybillingproductdetailsparams)|The products to purchase in this flow|
|options|[GooglePlayBillingFlowOptions](products#googleplaybillingflowoptions)|Options controlling the billing flow|

<br>

**Returns:**

> [GooglePlayBillingResult](connection#googleplaybillingresult)

<br>

**Example:**

```gml
var _items = [
    { product_id: "single_time_purchase" }
];

var _result = play_billing_launch_billing_flow(_items);
if (_result.code != GooglePlayBillingResponseCode.Ok) {
    show_debug_message($"Failed to launch billing flow: {_result.code}");
}
// The purchase outcome itself arrives later through play_billing_init's callback.
```
This code launches the purchase flow for a single one-time product.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProductType

This enumeration contains the product types used throughout the extension.

These constants are referenced by the following functions:

* [play_billing_query_purchases_async](purchases#play_billing_query_purchases_async)

These constants are referenced by the following structs:

* [GooglePlayBillingProductInput](products#googleplaybillingproductinput)
* [GooglePlayBillingUnfetchedProduct](products#googleplaybillingunfetchedproduct)
* [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)

<br>

|Member|Description|
|----|----|
|`InApp`|A one-time product (managed product).|
|`Subscription`|A subscription product.|
|`Unknown`|The product type could not be determined.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingSubscriptionReplacementMode

This enumeration contains the ways an existing subscription can be replaced by [GooglePlayBillingSubscriptionUpdateParams](products#googleplaybillingsubscriptionupdateparams).

These constants are referenced by the following structs:

* [GooglePlayBillingSubscriptionUpdateParams](products#googleplaybillingsubscriptionupdateparams)

<br>

|Member|Description|
|----|----|
|`UnknownReplacementMode`|No replacement mode specified; the billing flow fails if a replacement is required.|
|`WithTimeProration`|The new plan takes effect immediately; remaining time from the old plan is credited towards the new plan's billing period.|
|`ChargeProratedPrice`|The new plan takes effect immediately and the user is charged the prorated price difference immediately.|
|`WithoutProration`|The new plan takes effect immediately without any proration.|
|`ChargeFullPrice`|The new plan takes effect immediately and the user is charged the new plan's full price immediately, without proration.|
|`Deferred`|The new plan takes effect when the old plan's current billing period expires.|
|`KeepExisting`|The existing plan is kept as-is; no replacement occurs.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingRecurrenceMode

This enumeration describes whether and how a [GooglePlayBillingPricingPhase](products#googleplaybillingpricingphase) repeats.

These constants are referenced by the following structs:

* [GooglePlayBillingPricingPhase](products#googleplaybillingpricingphase)

<br>

|Member|Description|
|----|----|
|`Unknown`|The recurrence mode could not be determined.|
|`InfiniteRecurring`|The phase repeats until the subscription is canceled.|
|`FiniteRecurring`|The phase repeats for a fixed number of billing periods (see `billing_cycle_count`).|
|`NonRecurring`|The phase does not repeat.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingUnfetchedProductStatus

This enumeration explains why a requested product could not be fetched, delivered as [GooglePlayBillingUnfetchedProduct](products#googleplaybillingunfetchedproduct)'s `status_code`.

These constants are referenced by the following structs:

* [GooglePlayBillingUnfetchedProduct](products#googleplaybillingunfetchedproduct)

<br>

|Member|Description|
|----|----|
|`Unknown`|The product could not be fetched for an unspecified reason.|
|`InvalidProductIdFormat`|The supplied product ID does not match the required format.|
|`ProductNotFound`|No product with the supplied ID exists.|
|`NoEligibleOffer`|No offer for the product is currently available to the user.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProductInput

This struct describes a single product to query with [play_billing_query_product_details_async](products#play_billing_query_product_details_async).

This struct is referenced by the following functions:

* [play_billing_query_product_details_async](products#play_billing_query_product_details_async)

<br>

|Member|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) as configured in the Play Console|
|product_type|[GooglePlayBillingProductType](products#googleplaybillingproducttype)|Whether the product is a one-time product or a subscription|
|dynamic_product_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The dynamic product token to use when querying a dynamically-priced product|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingSubscriptionUpdateParams

This struct is nested inside [GooglePlayBillingProductDetailsParams](products#googleplaybillingproductdetailsparams) to replace (upgrade or downgrade) an existing subscription as part of [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow).

This struct is referenced by the following structs:

* [GooglePlayBillingProductDetailsParams](products#googleplaybillingproductdetailsparams)

<br>

|Member|Type|Description|
|----|----|----|
|old_purchase_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The purchase token of the subscription being replaced|
|old_product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID of the subscription being replaced|
|replacement_mode|[GooglePlayBillingSubscriptionReplacementMode](products#googleplaybillingsubscriptionreplacementmode)|How the replacement should be prorated/timed|
|original_external_transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Only supply this when the subscription being replaced was originally purchased through alternative billing|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingFlowOptions

This struct configures options for [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow). Every member is optional; Google applies only the options actually present.

This struct is referenced by the following functions:

* [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow)

<br>

|Member|Type|Description|
|----|----|----|
|is_offer_personalized|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the price shown to the user was personalized using automated decision-making, as required by some regional regulations|
|obfuscated_account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An obfuscated identifier for the user's in-game account, echoed back on the resulting [GooglePlayBillingPurchase](purchases#googleplaybillingpurchase); must not contain PII and must not exceed 64 characters|
|obfuscated_profile_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An obfuscated identifier for the user's in-game profile, echoed back on the resulting [GooglePlayBillingPurchase](purchases#googleplaybillingpurchase); must not contain PII and must not exceed 64 characters|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingRentalDetails

This struct is nested inside [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails) when the offer is a rental.

This struct is referenced by the following structs:

* [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|rental_period|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The rental viewing period, in ISO 8601 duration format (e.g. `"P7D"` for seven days)|
|rental_expiration_period|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The period after which the rental expires once playback starts, in ISO 8601 duration format|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingPreorderDetails

This struct is nested inside [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails) when the offer is a preorder.

This struct is referenced by the following structs:

* [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|preorder_release_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The scheduled release time, as milliseconds since epoch|
|preorder_presale_end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time the presale period ends, as milliseconds since epoch|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingDiscountAmount

This struct is nested inside [GooglePlayBillingDiscountDisplayInfo](products#googleplaybillingdiscountdisplayinfo).

This struct is referenced by the following structs:

* [GooglePlayBillingDiscountDisplayInfo](products#googleplaybillingdiscountdisplayinfo)

<br>

|Member|Type|Description|
|----|----|----|
|formatted_discount_amount|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The discount amount, formatted for display including the currency symbol|
|discount_amount_micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The discount amount in micros, where 1,000,000 micros equals one unit of the currency|
|discount_amount_currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The discount's currency, as an ISO 4217 code|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingLimitedQuantityInfo

This struct is nested inside [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails) when the offer has a limited purchase quantity.

This struct is referenced by the following structs:

* [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|maximum_quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum quantity that can ever be purchased for this offer|
|remaining_quantity|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The quantity still available for purchase|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingValidTimeWindow

This struct is nested inside [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails) when the offer is only valid during a specific time window.

This struct is referenced by the following structs:

* [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|start_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time the offer becomes valid, as milliseconds since epoch|
|end_time|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The time the offer stops being valid, as milliseconds since epoch|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingPricingPhase

This struct describes a single pricing phase of a subscription offer, as found inside [GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails)'s `pricing_phases`.

This struct is referenced by the following structs:

* [GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|formatted_price|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phase's price, formatted for display including the currency symbol|
|price_amount_micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The phase's price in micros, where 1,000,000 micros equals one unit of the currency (`0` for a free trial phase)|
|price_currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phase's currency, as an ISO 4217 code|
|billing_cycle_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of billing cycles this phase lasts, only meaningful when `recurrence_mode` is `GooglePlayBillingRecurrenceMode.FiniteRecurring`|
|billing_period|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The phase's billing period, in ISO 8601 duration format (e.g. `"P1M"` for monthly)|
|recurrence_mode|[GooglePlayBillingRecurrenceMode](products#googleplaybillingrecurrencemode)|Whether and how this phase repeats|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingInstallmentPlanDetails

This struct is nested inside [GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails) when the offer is billed as fixed installments.

This struct is referenced by the following structs:

* [GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|commitment_payments_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of payments the user commits to for the initial commitment period|
|subsequent_commitment_payments_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of payments for each subsequent commitment period after the first, once the plan auto-renews|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingUnfetchedProduct

This struct is delivered inside [GooglePlayBillingProductDetailsQueryResult](products#googleplaybillingproductdetailsqueryresult) for every requested product that could not be fetched.

This struct is referenced by the following structs:

* [GooglePlayBillingProductDetailsQueryResult](products#googleplaybillingproductdetailsqueryresult)

<br>

|Member|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) that could not be fetched|
|product_type|[GooglePlayBillingProductType](products#googleplaybillingproducttype)|The product type that was requested|
|status_code|[GooglePlayBillingUnfetchedProductStatus](products#googleplaybillingunfetchedproductstatus)|Why the product could not be fetched|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProductDetailsParams

This struct describes a single item to purchase in a call to [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow).

This struct is referenced by the following functions:

* [play_billing_launch_billing_flow](products#play_billing_launch_billing_flow)

<br>

|Member|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) to purchase; must already be cached by [play_billing_query_product_details_async](products#play_billing_query_product_details_async)|
|offer_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer token of the specific offer to purchase (see [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)/[GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails)); when omitted, the product's default offer is used|
|subscription_replacement|[GooglePlayBillingSubscriptionUpdateParams](products#googleplaybillingsubscriptionupdateparams)|Only for subscription upgrades/downgrades; supply on at most one item per billing flow|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingDiscountDisplayInfo

This struct is nested inside [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails) when the offer is discounted.

This struct is referenced by the following structs:

* [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)

<br>

|Member|Type|Description|
|----|----|----|
|percentage_discount|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The discount, as a whole-number percentage off the full price|
|discount_amount|[GooglePlayBillingDiscountAmount](products#googleplaybillingdiscountamount)|The discount, as a formatted currency amount|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingSubscriptionOfferDetails

This struct describes a single subscription offer, as found inside [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)'s `subscription_offer_details`.

This struct is referenced by the following structs:

* [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)

<br>

|Member|Type|Description|
|----|----|----|
|base_plan_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The base plan ID this offer belongs to|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID, if this offer is a discounted offer on top of the base plan|
|offer_tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Developer-defined tags associated with this offer|
|offer_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The token to pass as `offer_token` on [GooglePlayBillingProductDetailsParams](products#googleplaybillingproductdetailsparams) to purchase this specific offer|
|pricing_phases|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingPricingPhase](products#googleplaybillingpricingphase)|The sequence of pricing phases (e.g. a free trial followed by the recurring price) for this offer|
|installment_plan_details|[GooglePlayBillingInstallmentPlanDetails](products#googleplaybillinginstallmentplandetails)|Present only when this offer is billed as fixed installments|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingOneTimePurchaseOfferDetails

This struct describes a single one-time purchase offer, as found inside [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)'s `one_time_purchase_offer_details`.

This struct is referenced by the following structs:

* [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)

<br>

|Member|Type|Description|
|----|----|----|
|formatted_price|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer's price, formatted for display including the currency symbol (e.g. `"€3.99"`)|
|price_amount_micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The offer's price in micros, where 1,000,000 micros equals one unit of the currency|
|price_currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer's currency, as an ISO 4217 code (e.g. `"EUR"`)|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID, if this is a discounted offer rather than the base price|
|offer_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The token to pass as `offer_token` on [GooglePlayBillingProductDetailsParams](products#googleplaybillingproductdetailsparams) to purchase this specific offer|
|offer_tags|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Developer-defined tags associated with this offer|
|purchase_option_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The purchase option ID this offer belongs to|
|full_price_micros|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The full (undiscounted) price in micros, present only on a discounted offer|
|rental_details|[GooglePlayBillingRentalDetails](products#googleplaybillingrentaldetails)|Present only when this offer is a rental|
|preorder_details|[GooglePlayBillingPreorderDetails](products#googleplaybillingpreorderdetails)|Present only when this offer is a preorder|
|discount_display_info|[GooglePlayBillingDiscountDisplayInfo](products#googleplaybillingdiscountdisplayinfo)|Present only on a discounted offer|
|limited_quantity_info|[GooglePlayBillingLimitedQuantityInfo](products#googleplaybillinglimitedquantityinfo)|Present only when this offer has a limited purchase quantity|
|valid_time_window|[GooglePlayBillingValidTimeWindow](products#googleplaybillingvalidtimewindow)|Present only when this offer is only valid during a specific time window|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProductDetails

This struct is delivered inside [GooglePlayBillingProductDetailsQueryResult](products#googleplaybillingproductdetailsqueryresult) for every product found by [play_billing_query_product_details_async](products#play_billing_query_product_details_async).

This struct is referenced by the following structs:

* [GooglePlayBillingProductDetailsQueryResult](products#googleplaybillingproductdetailsqueryresult)

<br>

|Member|Type|Description|
|----|----|----|
|product_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product ID (SKU) as configured in the Play Console|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product's display name|
|title|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product's title, including the app name, as shown by the Play Store|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product's description|
|product_type|[GooglePlayBillingProductType](products#googleplaybillingproducttype)|Whether the product is a one-time product or a subscription|
|one_time_purchase_offer_details|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingOneTimePurchaseOfferDetails](products#googleplaybillingonetimepurchaseofferdetails)|The one-time purchase offers for this product; empty for subscriptions|
|subscription_offer_details|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingSubscriptionOfferDetails](products#googleplaybillingsubscriptionofferdetails)|The subscription offers for this product; empty for one-time products|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayBillingProductDetailsQueryResult

This struct is delivered by [play_billing_query_product_details_async](products#play_billing_query_product_details_async).

This struct is referenced by the following functions:

* [play_billing_query_product_details_async](products#play_billing_query_product_details_async)

<br>

|Member|Type|Description|
|----|----|----|
|products|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingProductDetails](products#googleplaybillingproductdetails)|The products that were found|
|unfetched_products|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [GooglePlayBillingUnfetchedProduct](products#googleplaybillingunfetchedproduct)|The requested products that could not be fetched, and why|

<br>


---
