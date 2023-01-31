# Quick Start Guide

This section aims to deliver an easy and simple set of examples that should help you get
started with your first project using the Google Play Billing extension. One thing to note before
starting is that some function calls trigger async responses, which can be listened to using the
ASYNC IN-APP PURCHASE event ([Asynchronous IAP Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/IAP.htm)).

## Initialization

The first thing to look for when creating a Google Play Billing project in GameMaker using this extension is initializing your API.

> __:information_source: NOTE__ In all code that follows it is assumed that you are calling [`GPBilling_Init`](Functions#gpbilling_init) yourself manually to initialize the extension. This part can be left out if you have the function set as the extension's Init function (the default).

```gml
// Before executing any other code we first need to initialize the Google Play
// Billing API. This initialization is done with a simple function call and 
// requires no arguments.
GPBilling_Init();

// After initialization you can connect to the store, this is necessary since
// we cannot buy/query products if we are not connected to our account. This
// function will trigger an ASYNC IN-APP PURCHASE event (similar to all the
// functions that trigger events in this extension).
var _error = GPBilling_ConnectToStore();

// The return value of this function can be ‘gpb_error_unknown’ or
// ‘gpb_no_error’ (these are constants, for more info see: Error Type)
if (_error == gpb_error_unknown)
{
	// At this point we know there was an error while requesting for
	// connection, and we can act accordingly.
}
else
{
	// The connection request was successful and we should look for a
	// callback response from it.
}
```

Given that the code above didn't produce any errors, we can listen to the callback response using the Async In-App Purchase event, following the code below:

```gml
switch(async_load[?"id"])
{
	// @triggered by GPBilling_ConnectToStore()
	case gpb_store_connect:

		// At this point we have just finished connecting to the store so
		// we can now add products/subscriptions. Only the ones that are
		// added locally can be purchased and queried.
		GPBilling_AddProduct(“single_time_purchase”);
		GPBilling_AddProduct(“consumable_purchase”);
		GPBilling_AddSubscription(“subscription_purchase”);
		// After adding the products you want to use locally, you can now
		// query their information. This is required if you want to use
		// any of the GPBilling_Sku_* functions.
		// Start by querying the products first, only then query the subscriptions.
		// Calling both at the same time may cause the Google API to error.
		GPBilling_QueryProducts();

		break;


	// @triggered by GPBilling_ConnectToStore()
	case gpb_store_connect_failed:

		// At this point we have failed to connect to the store.
		// You can now add logic to handle the problem.
		break;

	// @triggered by GPBilling_QueryProducts()
	case gpb_product_data_response:

		// At this point we have a product data response from the call to
		// GPBilling_QueryProducts. Check if it is successful and 
		// if it is, query the subscriptions next.
		var _json = async_load[? "json_response"];
		var _map = json_decode(_json);
		if _map[? "success"] == true
			{
				// Process the result of the products query first
				

				// Then query the subscriptions
				GPBilling_QuerySubscriptions();
			}
		ds_map_destroy(_map);

		break;
	
	// @triggered by GPBilling_QuerySubscriptions()
	case gpb_subscription_data_response:

		// At this point we have a subscription data response
		// after first having received a product data response.
		// Process this subscription data.
		var _json = async_load[? "json_response"];
		var _map = json_decode(_json);
		if _map[? "success"] == true
			{
				// Process the result of the subscriptions query first


				// Now that we know the product data and subscription data
				// we can track what was purchased and what not.
				// This is done using GPBilling_QueryPurchasesAsync with a given sku type.
				GPBilling_QueryPurchasesAsync(gpb_purchase_skutype_inapp);
			}
		ds_map_destroy(_map);

		break;
}
```

## Querying Purchases

Another important step while developing an app with IAP is to track what was purchased and what was not. Maybe you want to make sure the user cannot buy something that was already bought or you want to check if a user has bought a given subscription. We can do this using the following steps:

1. Connect to the store (see: [Initialization](#initialization))
2. Add the products/subscriptions locally (see: [Initialization](#initialization))
3. Use the [`GPBilling_QueryPurchasesAsync`](Functions#gpbilling_querypurchasesasync) function with a given sku type ([Sku Type](Constants#sku-type))

Let’s jump into the fully documented code sample below:

```gml
// After the first two steps are complete we can now use the extension
// functionality to help with the process.
// For this we first make a call to GPBilling_QueryPurchasesAsync
// that will trigger a gpb_query_purchase_async response in the IAP event: 

switch(async_load[?"id"])
{
	// Other cases...

	case gpb_query_purchase_async:

		if (async_load[? "success"])
    	{
			var queryJson = async_load[? "response_json"];

			// Now we can proceed. We will use json_parse since it generates
			// structs/arrays that are easier to handle and don’t need manual
			// disposal.
			var queryData = json_parse(queryJson);

			// The query data now has a 'success' variable that holds a boolean
			// depending on whether or not the query was successful.
			if (queryData.success)
			{
				// We can now access the 'purchases' array that stores a list of
				// all the products owned by the user.
				var purchasesArray = queryData.purchases;

				// Loop through the array of purchases
				var purchase, purchasesCount = array_length(purchasesArray);
				for (var i = 0; i < purchasesCount; i++)
				{
					purchase = purchasesArray[i];

					// Now we have access to all the purchase data that can be
					// stored for later use; please refer to the previous
					// version's documentation for more details.
					//
					// 	purchase.orderId
					// 	purchase.packageName
					// 	purchase.productId
					// 	purchase.purchaseTime
					// 	purchase.purchaseState
					// 	purchase.autoRenewing
					//	purchase.acknowledged
					//
				}
			}
			else
			{
				// Data query was not successful at this point so there is an
				// extra property available - 'responseCode' - that will store one
				// of the Google Play Store error codes (Error Type).
			}
		}

		break;
}
```

## One-time Purchases

There are three types of IAPs you might use in your project; this section will deal with one-time purchases. These purchases are bought only once and cannot be bought anymore after that. The life-cycle of this type of purchase is:

1. Connect to the store (see: [Initialization](#initialization))
2. Add the products/subscriptions locally (see: [Initialization](#initialization))
3. Purchasing the product
4. Waiting for a receipt callback & verifying the purchase (see: [Verification](#verification))
5. Acknowledging the purchase
6. Waiting for an Acknowledge callback
7. Rewarding the user with the corresponding item.

These steps are essential for correct use of the API. For a quick set-up let’s look into the fully documented code sample provided below (the first two steps can be checked above).

Step 3 - For this specific case we are using a button click to trigger the purchase; you can use whatever method you see fit.

Step 4/5 - Given that the code above didn’t produce any errors we can listen to the callback response using the Async In-App Purchase event, following the code below:

Step 6/7 - Given that the code above didn’t produce any errors we can listen to the callback response using the Async In-App Purchase event and reward the user accordingly, following the code below:

## Consumables

One other type of IAPs is the consumables; this section will deal with them. These purchases can be bought multiple times. The life-cycle of this type of purchase is mostly similar to the previous section ([One-time Purchases](#one-time-purchases)) with just a couple of changes:

1. Connect to the store (see: [Initialization](#initialization))
2. Add the products/subscriptions locally (see: [Initialization](#initialization))
3. Purchasing the product (see: [One-time Purchases](#one-time-purchases))
4. Waiting for a receipt callback & verifying the purchase (see: [Verification](#verification))
5. Consume the purchase
6. Waiting for a Consume callback
7. Rewarding the user with the corresponding item.

These steps are essential for a correct use of the API. For a quick set up let’s look into the fully documented code sample provided below.

Step 5 - For this specific case we will start the guide mid-way through since you can follow the previous section to understand how it works. The main changes occur after the purchase has been verified.

Step 6/7 - Given that the code above didn’t produce any errors we can listen to the callback response using the Async In-App Purchase event and reward the user accordingly, following the code below:

## Subscriptions

The last type of IAP you might encounter are subscriptions; this section will deal with how to purchase subscriptions. These purchases are bought and remain unavailable until the subscription period ends. The life-cycle of this type of purchase is:

1. Connect to the store (see: Initialization)
2. Add the products/subscriptions locally (see: Initialization)
3. Purchasing the subscription
4. Waiting for a receipt callback & verifying the purchase (see: Verification)
5. Acknowledging the purchased (see: One-time Purchases)
6. Waiting for a acknowledge callback (see: One-time Purchases)
7. Rewarding the user with the corresponding item (see: One-time Purchases)

These steps are essential for correct use of the API. For a quick set up let’s look into the fully documented code sample provided below.

Step 3 - For this guide the only change occurs during purchase and we shall cover the changes from previous purchase.

The main difference is in the [GPBilling_PurchaseSubscription](Functions#gpbilling_purchasesubscription) function; this function must be used when we want to purchase an item that is a subscription.

## Verification

The verification step in a purchase life-cycle is very important and might be the entry point for spoofing your game. We can have two approaches for that; firstly, a more academic implementation that is more vulnerable and not recommended for enterprise standards, and secondly a more advanced implementation that requires the use of a personal server.

### Simple Version

For the simple version (the one used in the demo) we can use the purchaseToken to verify the purchase following the code below:



### Advanced Version

For the advanced version a complete “How To” will not be explained since it would be necessary to build your own server and implementations may vary depending on your project.

1. You will need to implement a server capable of handling http requests
2. Use Google auth protocol API to contact Google Store and perform verification.
3. Then from the client side (GameMaker) you can create an [http_get](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asynchronous_Functions/HTTP/http_get.htm) request building your own url and querying the server for verification.

This is implemented in the demo project but is commented out, but you can go in and test it if you need to. To debug the provided IAP verification server follow these simple steps:

1. make sure you have node-js installed on your system ([installation](https://nodejs.org/en/))
2. extract the ”nodejs-verification-server.zip” into a folder of your liking (desktop)
3. using a command prompt navigate to the “nodejs-verification-server” folder
4. use the command npm install (to install the dependencies)
5. follow the instructions in the file private/credentials.js to create your API access key.
6. use the command npm start (to start the server)

Now follow these next steps on the client side (GameMaker project):

1. Go to the Async IAP Event inside Obj_GooglePlayBilling and uncomment the code block that is there.
2. Replace the address value with your local machine IP address (you can check that using ipconfig in your command prompt window). An example for the address we can use is “192.168.1.129”.

![](assets/images/cmd_ipconfig_output.png)

3. You should now go to the `Game Options` -> `Android` -> `Permissions` -> `Inject to Android Application Tag`, and add the following code there:

```
android:usesCleartextTraffic="true"
```

4. Running the example project and buying the subscription will validate the subscription successfully and pop up the async message box.

> __:information_source: NOTE__ This is a demo implementation of a dedicated server to verify your purchases. The included server is able to check both subscriptions and in-app purchases (consumables & single-time) and should give you an idea of how Google API interaction should be handled.