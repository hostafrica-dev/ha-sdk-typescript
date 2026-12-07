# HmailApi

All URIs are relative to *https://api.hostafrica.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createHmailAccount**](HmailApi.md#createhmailaccount) | **POST** /hmail/create-hmail-account |  |
| [**createHmailAlias**](HmailApi.md#createhmailalias) | **POST** /hmail/create-hmail-alias |  |
| [**createHmailForwarder**](HmailApi.md#createhmailforwarder) | **POST** /hmail/create-hmail-forwarder |  |
| [**deleteHmailAlias**](HmailApi.md#deletehmailalias) | **POST** /hmail/delete-hmail-alias |  |
| [**deleteHmailForwarder**](HmailApi.md#deletehmailforwarder) | **POST** /hmail/delete-hmail-forwarder |  |
| [**getHmailConnectionInfo**](HmailApi.md#gethmailconnectioninfo) | **POST** /hmail/get-hmail-connection-info |  |
| [**getHmailQuota**](HmailApi.md#gethmailquota) | **POST** /hmail/get-hmail-quota |  |
| [**getHmailServiceInfo**](HmailApi.md#gethmailserviceinfo) | **POST** /hmail/get-hmail-service-info |  |
| [**listHmailAccounts**](HmailApi.md#listhmailaccounts) | **POST** /hmail/list-hmail-accounts |  |
| [**listHmailAliases**](HmailApi.md#listhmailaliases) | **POST** /hmail/list-hmail-aliases |  |
| [**listHmailForwarders**](HmailApi.md#listhmailforwarders) | **POST** /hmail/list-hmail-forwarders |  |
| [**listHmailServices**](HmailApi.md#listhmailservices) | **POST** /hmail/list-hmail-services |  |
| [**updateHmailAccount**](HmailApi.md#updatehmailaccount) | **POST** /hmail/update-hmail-account |  |



## createHmailAccount

> CreateHmailAccountResponseContent createHmailAccount(createHmailAccountRequestContent)



Creates a mailbox on an HMailPlus service. Upstream manage action: create_email_account. Pass local part or full address in mail; password is never logged. first_name and last_name are required: the mailbox provider rejects creation when either is missing.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { CreateHmailAccountRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // CreateHmailAccountRequestContent
    createHmailAccountRequestContent: ...,
  } satisfies CreateHmailAccountRequest;

  try {
    const data = await api.createHmailAccount(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **createHmailAccountRequestContent** | [CreateHmailAccountRequestContent](CreateHmailAccountRequestContent.md) |  | |

### Return type

[**CreateHmailAccountResponseContent**](CreateHmailAccountResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | CreateHmailAccount 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createHmailAlias

> CreateHmailAliasResponseContent createHmailAlias(createHmailAliasRequestContent)



Creates an alias for a mailbox. Upstream manage action: create_email_alias.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { CreateHmailAliasRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // CreateHmailAliasRequestContent
    createHmailAliasRequestContent: ...,
  } satisfies CreateHmailAliasRequest;

  try {
    const data = await api.createHmailAlias(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **createHmailAliasRequestContent** | [CreateHmailAliasRequestContent](CreateHmailAliasRequestContent.md) |  | |

### Return type

[**CreateHmailAliasResponseContent**](CreateHmailAliasResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | CreateHmailAlias 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createHmailForwarder

> CreateHmailForwarderResponseContent createHmailForwarder(createHmailForwarderRequestContent)



Creates an email forwarder. Upstream manage action: create_email_forwarder.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { CreateHmailForwarderRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // CreateHmailForwarderRequestContent
    createHmailForwarderRequestContent: ...,
  } satisfies CreateHmailForwarderRequest;

  try {
    const data = await api.createHmailForwarder(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **createHmailForwarderRequestContent** | [CreateHmailForwarderRequestContent](CreateHmailForwarderRequestContent.md) |  | |

### Return type

[**CreateHmailForwarderResponseContent**](CreateHmailForwarderResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | CreateHmailForwarder 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteHmailAlias

> DeleteHmailAliasResponseContent deleteHmailAlias(deleteHmailAliasRequestContent)



Deletes an alias from a mailbox. Upstream manage action: delete_email_alias.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { DeleteHmailAliasRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // DeleteHmailAliasRequestContent
    deleteHmailAliasRequestContent: ...,
  } satisfies DeleteHmailAliasRequest;

  try {
    const data = await api.deleteHmailAlias(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **deleteHmailAliasRequestContent** | [DeleteHmailAliasRequestContent](DeleteHmailAliasRequestContent.md) |  | |

### Return type

[**DeleteHmailAliasResponseContent**](DeleteHmailAliasResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | DeleteHmailAlias 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteHmailForwarder

> DeleteHmailForwarderResponseContent deleteHmailForwarder(deleteHmailForwarderRequestContent)



Deletes an email forwarder by source address. Upstream manage action: delete_email_forwarder.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { DeleteHmailForwarderRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // DeleteHmailForwarderRequestContent
    deleteHmailForwarderRequestContent: ...,
  } satisfies DeleteHmailForwarderRequest;

  try {
    const data = await api.deleteHmailForwarder(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **deleteHmailForwarderRequestContent** | [DeleteHmailForwarderRequestContent](DeleteHmailForwarderRequestContent.md) |  | |

### Return type

[**DeleteHmailForwarderResponseContent**](DeleteHmailForwarderResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | DeleteHmailForwarder 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getHmailConnectionInfo

> GetHmailConnectionInfoResponseContent getHmailConnectionInfo(getHmailConnectionInfoRequestContent)



Returns HMailPlus IMAP/POP3/SMTP and webmail connection settings (static HostAfrica HMailPlus hosts). Optionally scopes to a service_id for agents that already resolved the service.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { GetHmailConnectionInfoRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // GetHmailConnectionInfoRequestContent (optional)
    getHmailConnectionInfoRequestContent: ...,
  } satisfies GetHmailConnectionInfoRequest;

  try {
    const data = await api.getHmailConnectionInfo(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **getHmailConnectionInfoRequestContent** | [GetHmailConnectionInfoRequestContent](GetHmailConnectionInfoRequestContent.md) |  | [Optional] |

### Return type

[**GetHmailConnectionInfoResponseContent**](GetHmailConnectionInfoResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | GetHmailConnectionInfo 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getHmailQuota

> GetHmailQuotaResponseContent getHmailQuota(getHmailQuotaRequestContent)



Returns mailbox, alias, and forwarder quota usage for an HMailPlus service. Upstream manage action: get_quota_info.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { GetHmailQuotaRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // GetHmailQuotaRequestContent
    getHmailQuotaRequestContent: ...,
  } satisfies GetHmailQuotaRequest;

  try {
    const data = await api.getHmailQuota(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **getHmailQuotaRequestContent** | [GetHmailQuotaRequestContent](GetHmailQuotaRequestContent.md) |  | |

### Return type

[**GetHmailQuotaResponseContent**](GetHmailQuotaResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | GetHmailQuota 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getHmailServiceInfo

> GetHmailServiceInfoResponseContent getHmailServiceInfo(getHmailServiceInfoRequestContent)



Returns basic HMailPlus service info (domain, context, hostname). Upstream manage action: get_service_info.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { GetHmailServiceInfoRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // GetHmailServiceInfoRequestContent
    getHmailServiceInfoRequestContent: ...,
  } satisfies GetHmailServiceInfoRequest;

  try {
    const data = await api.getHmailServiceInfo(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **getHmailServiceInfoRequestContent** | [GetHmailServiceInfoRequestContent](GetHmailServiceInfoRequestContent.md) |  | |

### Return type

[**GetHmailServiceInfoResponseContent**](GetHmailServiceInfoResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | GetHmailServiceInfo 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listHmailAccounts

> ListHmailAccountsResponseContent listHmailAccounts(listHmailAccountsRequestContent)



Lists mailboxes on an HMailPlus service. Upstream manage action: get_email_accounts.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { ListHmailAccountsRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // ListHmailAccountsRequestContent
    listHmailAccountsRequestContent: ...,
  } satisfies ListHmailAccountsRequest;

  try {
    const data = await api.listHmailAccounts(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **listHmailAccountsRequestContent** | [ListHmailAccountsRequestContent](ListHmailAccountsRequestContent.md) |  | |

### Return type

[**ListHmailAccountsResponseContent**](ListHmailAccountsResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | ListHmailAccounts 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listHmailAliases

> ListHmailAliasesResponseContent listHmailAliases(listHmailAliasesRequestContent)



Lists email aliases on an HMailPlus service. Upstream manage action: get_email_aliases.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { ListHmailAliasesRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // ListHmailAliasesRequestContent
    listHmailAliasesRequestContent: ...,
  } satisfies ListHmailAliasesRequest;

  try {
    const data = await api.listHmailAliases(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **listHmailAliasesRequestContent** | [ListHmailAliasesRequestContent](ListHmailAliasesRequestContent.md) |  | |

### Return type

[**ListHmailAliasesResponseContent**](ListHmailAliasesResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | ListHmailAliases 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listHmailForwarders

> ListHmailForwardersResponseContent listHmailForwarders(listHmailForwardersRequestContent)



Lists email forwarders on an HMailPlus service. Upstream manage action: get_email_forwarders.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { ListHmailForwardersRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // ListHmailForwardersRequestContent
    listHmailForwardersRequestContent: ...,
  } satisfies ListHmailForwardersRequest;

  try {
    const data = await api.listHmailForwarders(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **listHmailForwardersRequestContent** | [ListHmailForwardersRequestContent](ListHmailForwardersRequestContent.md) |  | |

### Return type

[**ListHmailForwardersResponseContent**](ListHmailForwardersResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | ListHmailForwarders 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listHmailServices

> ListHmailServicesResponseContent listHmailServices()



Lists HMailPlus (Open-Xchange) email services for the authenticated client. Filters upstream GET /api/v1/services to product_module&#x3D;openxchange.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { ListHmailServicesRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  try {
    const data = await api.listHmailServices();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ListHmailServicesResponseContent**](ListHmailServicesResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | ListHmailServices 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateHmailAccount

> UpdateHmailAccountResponseContent updateHmailAccount(updateHmailAccountRequestContent)



Updates a mailbox on an HMailPlus service (name fields, display name, optional password). Upstream manage action: update_email_account.

### Example

```ts
import {
  Configuration,
  HmailApi,
} from '@hostafrica/ha-sdk-typescript';
import type { UpdateHmailAccountRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HmailApi(config);

  const body = {
    // UpdateHmailAccountRequestContent
    updateHmailAccountRequestContent: ...,
  } satisfies UpdateHmailAccountRequest;

  try {
    const data = await api.updateHmailAccount(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **updateHmailAccountRequestContent** | [UpdateHmailAccountRequestContent](UpdateHmailAccountRequestContent.md) |  | |

### Return type

[**UpdateHmailAccountResponseContent**](UpdateHmailAccountResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | UpdateHmailAccount 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **404** | ResourceNotFoundError 404 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

