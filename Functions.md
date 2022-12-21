# Functions

## GPBilling_Init

### Changes

This function will **not be called automatically anymore** and must be manually called before any other Billing API functions.

### Description

This function will initialize the Google Play Billing API.

### Syntax

```gml
GPBilling_Init();
```

### Returns

> N/A

### Example

> N/A

## GPBilling_ConnectToStore

### Description

This function will attempt to connect the Google Play Billing API with the Play store. When you call this function, it will return one the constants listed below to inform you of the status of the connection attempt. This function **must be called before calling any other IAP functions** and the return status should be [`gpb_no_error`](Constants#error-type). This does not, however, mean that the Store is available, only that the connection *attempt* has been successful. Before you can successfully define, query or purchase any products, you must ensure that the connection is valid.

To check the availability of the Play Store, the function will also trigger one of two callbacks in the **Asynchronous IAP Event** (when the initial returned status is [`gpb_no_error`](Constants#error-type)). In this event, the async_load DS map will have the following constants returned for the “id” key:

|Constant|Value|Description|
|---|---|---|
|gpb_store_connect|2005|The API has connected to the Google Play store.|
|gpb_store_connect_failed|2006|The API has failed to connect to the Google Play store.|

### Syntax

```gml
GPBilling_ConnectToStore();
```

### Returns

> [gpb_error_unknown](Constants#error-type) or [gpb_no_errorf](Constants#error-type)

### Example

