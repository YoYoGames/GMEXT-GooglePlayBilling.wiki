# Constants

## Event Type

|Constant|Description|Value|
|---|---|---|
|gpb_iap_receipt|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains data on a purchase request|12001|
|gpb_purchase_status|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains data on the status of a purchase|12002|
|gpb_product_data_response|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a product data response|12003|
|gpb_store_connect|The API has connected to the Google Play Store.|12005|
|gpb_store_connect_failed|The API has failed to connect to the Google Play Store.|12006|
|gpb_product_consume_response|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a consume response|12007|
|gpb_acknowledge_purchase_response|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a purchase response|12008|
|gpb_subscription_data_response|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains a subscriptions query response|12009|
|gpb_query_purchase_async|The [`async_load`](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Variables/Builtin_Global_Variables/async_load.htm) DS map contains an async purchase query response|12010|

## Error Type

|Constant|Description|Value|
|---|---|---|
|gpb_error_unknown|An unknown error occurred|-1|
|gpb_no_error|The Billing API has been initialised correctly.|0|
|gpb_error_not_initialised|The Billing API has not been initialised before calling this function.|1|
|gpb_error_no_skus|There are no SKUs in the product list or subscription list.|2|
|gpb_error_selected_sku_list_empty|You have tried to purchase a subscription when there is no subscription in the list (although there may be products in the list)|3|

## Purchase State

|Constant|Description|Value|
|---|---|---|
|gpb_purchase_state_pending|The purchase is pending|13002|
|gpb_purchase_state_purchased|The purchase is purchased|13001|
|gpb_purchase_state_unspecified|The purchase state is unspecified|13000|

## SKU Type

|Constant|Description|Value|
|---|---|---|
|gpb_purchase_skutype_inapp|This constant indicates that the product is a consumable purchase.|"inapp"|
|gpb_purchase_skutype_subs|This constant indicates that the product is a subscription purchase.|"subs"|