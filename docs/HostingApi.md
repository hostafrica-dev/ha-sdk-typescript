# HostingApi

All URIs are relative to *https://api.hostafrica.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**hostingCronList**](HostingApi.md#hostingcronlist) | **POST** /hosting/list-crons |  |
| [**hostingDatabasesCreate**](HostingApi.md#hostingdatabasescreate) | **POST** /hosting/create-database |  |
| [**hostingDatabasesCreateWithUser**](HostingApi.md#hostingdatabasescreatewithuser) | **POST** /hosting/create-database-with-user |  |
| [**hostingDatabasesGet**](HostingApi.md#hostingdatabasesget) | **POST** /hosting/get-database |  |
| [**hostingDatabasesList**](HostingApi.md#hostingdatabaseslist) | **POST** /hosting/list-databases |  |
| [**hostingDbUserCreate**](HostingApi.md#hostingdbusercreate) | **POST** /hosting/create-db-user |  |
| [**hostingDbUserGet**](HostingApi.md#hostingdbuserget) | **POST** /hosting/get-db-user |  |
| [**hostingDbUserList**](HostingApi.md#hostingdbuserlist) | **POST** /hosting/list-db-users |  |
| [**hostingDbUserListDatabases**](HostingApi.md#hostingdbuserlistdatabases) | **POST** /hosting/list-db-user-databases |  |
| [**hostingDbUserListForDatabase**](HostingApi.md#hostingdbuserlistfordatabase) | **POST** /hosting/list-db-users-for-database |  |
| [**hostingFilemanagerDownload**](HostingApi.md#hostingfilemanagerdownload) | **POST** /hosting/download-file |  |
| [**hostingFilemanagerList**](HostingApi.md#hostingfilemanagerlist) | **POST** /hosting/list-files |  |
| [**hostingFilemanagerMkdir**](HostingApi.md#hostingfilemanagermkdir) | **POST** /hosting/create-directory |  |
| [**hostingFilemanagerStat**](HostingApi.md#hostingfilemanagerstat) | **POST** /hosting/get-file-stat |  |
| [**hostingFilemanagerUpload**](HostingApi.md#hostingfilemanagerupload) | **POST** /hosting/upload-file |  |
| [**hostingPopCreate**](HostingApi.md#hostingpopcreate) | **POST** /hosting/create-email |  |
| [**hostingPopList**](HostingApi.md#hostingpoplist) | **POST** /hosting/list-emails |  |
| [**hostingPopModify**](HostingApi.md#hostingpopmodify) | **POST** /hosting/update-email |  |
| [**hostingPopQuota**](HostingApi.md#hostingpopquota) | **POST** /hosting/get-email-quota |  |
| [**hostingSession**](HostingApi.md#hostingsession) | **POST** /hosting/get-session |  |
| [**hostingSessionState**](HostingApi.md#hostingsessionstate) | **POST** /hosting/get-session-state |  |
| [**hostingSessionUserConfig**](HostingApi.md#hostingsessionuserconfig) | **POST** /hosting/get-session-user-config |  |
| [**hostingSessionUserUsage**](HostingApi.md#hostingsessionuserusage) | **POST** /hosting/get-session-user-usage |  |
| [**hostingSiteBackupCreate**](HostingApi.md#hostingsitebackupcreate) | **POST** /hosting/create-site-backup |  |
| [**hostingSiteBackupList**](HostingApi.md#hostingsitebackuplist) | **POST** /hosting/list-site-backups |  |
| [**hostingSubdomainCreate**](HostingApi.md#hostingsubdomaincreate) | **POST** /hosting/create-subdomain |  |
| [**hostingSubdomainList**](HostingApi.md#hostingsubdomainlist) | **POST** /hosting/list-subdomains |  |
| [**hostingWordpressLocations**](HostingApi.md#hostingwordpresslocations) | **POST** /hosting/list-wordpress-locations |  |
| [**hostingWordpressLocationsLocationIdConfig**](HostingApi.md#hostingwordpresslocationslocationidconfig) | **POST** /hosting/get-wordpress-config |  |
| [**hostingWordpressLocationsLocationIdOptions**](HostingApi.md#hostingwordpresslocationslocationidoptions) | **POST** /hosting/get-wordpress-options |  |
| [**hostingWordpressLocationsLocationIdUsers**](HostingApi.md#hostingwordpresslocationslocationidusers) | **POST** /hosting/list-wordpress-users |  |
| [**hostingWordpressLocationsLocationIdWordpress**](HostingApi.md#hostingwordpresslocationslocationidwordpress) | **POST** /hosting/get-wordpress |  |



## hostingCronList

> HostingCronListResponseContent hostingCronList(hostingCronListRequestContent)



List cron jobs for the current user. Returns schedule fields and job ids only — command text is omitted (L5). &#x60;&#x60;PATH&#x60;&#x60; is stripped. Returns: dict: Sanitised API response (&#x60;&#x60;jobs[]&#x60;&#x60; + &#x60;&#x60;MAILTO&#x60;&#x60;). Args: service_id: Hosting service id to act on.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingCronListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingCronListRequestContent
    hostingCronListRequestContent: ...,
  } satisfies HostingCronListRequest;

  try {
    const data = await api.hostingCronList(body);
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
| **hostingCronListRequestContent** | [HostingCronListRequestContent](HostingCronListRequestContent.md) |  | |

### Return type

[**HostingCronListResponseContent**](HostingCronListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingCronList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDatabasesCreate

> HostingDatabasesCreateResponseContent hostingDatabasesCreate(hostingDatabasesCreateRequestContent)



Create an empty MySQL database. Args: service_id: Hosting service id to act on. database (string): Database name (without username prefix if DA adds it) charset (string): Optional charset collation (string): Optional collation Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDatabasesCreateRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDatabasesCreateRequestContent
    hostingDatabasesCreateRequestContent: ...,
  } satisfies HostingDatabasesCreateRequest;

  try {
    const data = await api.hostingDatabasesCreate(body);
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
| **hostingDatabasesCreateRequestContent** | [HostingDatabasesCreateRequestContent](HostingDatabasesCreateRequestContent.md) |  | |

### Return type

[**HostingDatabasesCreateResponseContent**](HostingDatabasesCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDatabasesCreate 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDatabasesCreateWithUser

> HostingDatabasesCreateWithUserResponseContent hostingDatabasesCreateWithUser(hostingDatabasesCreateWithUserRequestContent)



Create a MySQL database and user together. Success response omits address/unixSocket (L6). Without a password, the user gets a random one that is not returned and the user sets their own in the HostAfrica panel. Args: service_id: Hosting service id to act on. database (string): Database name dbuser (string): Optional DB username (defaults to database name) charset (string): Optional charset collation (string): Optional collation host_patterns (array): Optional host patterns (e.g. localhost, %) p

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDatabasesCreateWithUserRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDatabasesCreateWithUserRequestContent
    hostingDatabasesCreateWithUserRequestContent: ...,
  } satisfies HostingDatabasesCreateWithUserRequest;

  try {
    const data = await api.hostingDatabasesCreateWithUser(body);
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
| **hostingDatabasesCreateWithUserRequestContent** | [HostingDatabasesCreateWithUserRequestContent](HostingDatabasesCreateWithUserRequestContent.md) |  | |

### Return type

[**HostingDatabasesCreateWithUserResponseContent**](HostingDatabasesCreateWithUserResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDatabasesCreateWithUser 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDatabasesGet

> HostingDatabasesGetResponseContent hostingDatabasesGet(hostingDatabasesGetRequestContent)



Get metadata for a single MySQL database. Args: service_id: Hosting service id to act on. database (string): Database name Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDatabasesGetRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDatabasesGetRequestContent
    hostingDatabasesGetRequestContent: ...,
  } satisfies HostingDatabasesGetRequest;

  try {
    const data = await api.hostingDatabasesGet(body);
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
| **hostingDatabasesGetRequestContent** | [HostingDatabasesGetRequestContent](HostingDatabasesGetRequestContent.md) |  | |

### Return type

[**HostingDatabasesGetResponseContent**](HostingDatabasesGetResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDatabasesGet 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDatabasesList

> HostingDatabasesListResponseContent hostingDatabasesList(hostingDatabasesListRequestContent)



List MySQL databases for the current user. Args: service_id: Hosting service id to act on. no_size (boolean): If true, skip computing database sizes Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDatabasesListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDatabasesListRequestContent
    hostingDatabasesListRequestContent: ...,
  } satisfies HostingDatabasesListRequest;

  try {
    const data = await api.hostingDatabasesList(body);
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
| **hostingDatabasesListRequestContent** | [HostingDatabasesListRequestContent](HostingDatabasesListRequestContent.md) |  | |

### Return type

[**HostingDatabasesListResponseContent**](HostingDatabasesListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDatabasesList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDbUserCreate

> HostingDbUserCreateResponseContent hostingDbUserCreate(hostingDbUserCreateRequestContent)



Create a MySQL database user. Without a password, the user gets a random one that is not returned and the user sets their own in the HostAfrica panel. Args: service_id: Hosting service id to act on. dbuser (string): Database username host_patterns (array): Optional host patterns (localhost, %, IPs) Returns: dict: API response from DirectAdmin, plus a &#x60;&#x60;note&#x60;&#x60; when the password was generated.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDbUserCreateRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDbUserCreateRequestContent
    hostingDbUserCreateRequestContent: ...,
  } satisfies HostingDbUserCreateRequest;

  try {
    const data = await api.hostingDbUserCreate(body);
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
| **hostingDbUserCreateRequestContent** | [HostingDbUserCreateRequestContent](HostingDbUserCreateRequestContent.md) |  | |

### Return type

[**HostingDbUserCreateResponseContent**](HostingDbUserCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDbUserCreate 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDbUserGet

> HostingDbUserGetResponseContent hostingDbUserGet(hostingDbUserGetRequestContent)



Get a single MySQL database user. Args: service_id: Hosting service id to act on. dbuser (string): Database username Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDbUserGetRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDbUserGetRequestContent
    hostingDbUserGetRequestContent: ...,
  } satisfies HostingDbUserGetRequest;

  try {
    const data = await api.hostingDbUserGet(body);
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
| **hostingDbUserGetRequestContent** | [HostingDbUserGetRequestContent](HostingDbUserGetRequestContent.md) |  | |

### Return type

[**HostingDbUserGetResponseContent**](HostingDbUserGetResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDbUserGet 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDbUserList

> HostingDbUserListResponseContent hostingDbUserList(hostingDbUserListRequestContent)



List MySQL database users for the current account. Args: service_id: Hosting service id to act on. include_temporary (boolean): Include temporary users Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDbUserListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDbUserListRequestContent
    hostingDbUserListRequestContent: ...,
  } satisfies HostingDbUserListRequest;

  try {
    const data = await api.hostingDbUserList(body);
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
| **hostingDbUserListRequestContent** | [HostingDbUserListRequestContent](HostingDbUserListRequestContent.md) |  | |

### Return type

[**HostingDbUserListResponseContent**](HostingDbUserListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDbUserList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDbUserListDatabases

> HostingDbUserListDatabasesResponseContent hostingDbUserListDatabases(hostingDbUserListDatabasesRequestContent)



List databases a user can access. Args: service_id: Hosting service id to act on. dbuser (string): Database username Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDbUserListDatabasesRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDbUserListDatabasesRequestContent
    hostingDbUserListDatabasesRequestContent: ...,
  } satisfies HostingDbUserListDatabasesRequest;

  try {
    const data = await api.hostingDbUserListDatabases(body);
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
| **hostingDbUserListDatabasesRequestContent** | [HostingDbUserListDatabasesRequestContent](HostingDbUserListDatabasesRequestContent.md) |  | |

### Return type

[**HostingDbUserListDatabasesResponseContent**](HostingDbUserListDatabasesResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDbUserListDatabases 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingDbUserListForDatabase

> HostingDbUserListForDatabaseResponseContent hostingDbUserListForDatabase(hostingDbUserListForDatabaseRequestContent)



List users attached to a database. Args: service_id: Hosting service id to act on. database (string): Database name include_temporary (boolean): Include temporary users Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingDbUserListForDatabaseRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingDbUserListForDatabaseRequestContent
    hostingDbUserListForDatabaseRequestContent: ...,
  } satisfies HostingDbUserListForDatabaseRequest;

  try {
    const data = await api.hostingDbUserListForDatabase(body);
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
| **hostingDbUserListForDatabaseRequestContent** | [HostingDbUserListForDatabaseRequestContent](HostingDbUserListForDatabaseRequestContent.md) |  | |

### Return type

[**HostingDbUserListForDatabaseResponseContent**](HostingDbUserListForDatabaseResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingDbUserListForDatabase 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingFilemanagerDownload

> HostingFilemanagerDownloadResponseContent hostingFilemanagerDownload(hostingFilemanagerDownloadRequestContent)



Read a site file inside public_html or private_html (including domains/&lt;domain&gt;/public_html), size-capped for MCP. Only HTML, CSS, JS, JSON, XML, SVG, text and Markdown files, PHP under wp-content/themes or wp-content/plugins, .htaccess, .user.ini, php.ini, error_log and debug.log can be read. Other PHP (web-root configs, includes, connection files) is panel only. Files elsewhere in the home directory, binary files, private keys, credential/config files and any text containing passwords, keys or

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingFilemanagerDownloadRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingFilemanagerDownloadRequestContent
    hostingFilemanagerDownloadRequestContent: ...,
  } satisfies HostingFilemanagerDownloadRequest;

  try {
    const data = await api.hostingFilemanagerDownload(body);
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
| **hostingFilemanagerDownloadRequestContent** | [HostingFilemanagerDownloadRequestContent](HostingFilemanagerDownloadRequestContent.md) |  | |

### Return type

[**HostingFilemanagerDownloadResponseContent**](HostingFilemanagerDownloadResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingFilemanagerDownload 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingFilemanagerList

> HostingFilemanagerListResponseContent hostingFilemanagerList(hostingFilemanagerListRequestContent)



List directory contents in the user\&#39;s home-chrooted file manager. Args: service_id: Hosting service id to act on. path (string): Directory path relative to home (default \&#39;.\&#39;) query (string): Optional name filter limit (integer): Optional max entries offset (integer): Optional offset for pagination Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingFilemanagerListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingFilemanagerListRequestContent
    hostingFilemanagerListRequestContent: ...,
  } satisfies HostingFilemanagerListRequest;

  try {
    const data = await api.hostingFilemanagerList(body);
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
| **hostingFilemanagerListRequestContent** | [HostingFilemanagerListRequestContent](HostingFilemanagerListRequestContent.md) |  | |

### Return type

[**HostingFilemanagerListResponseContent**](HostingFilemanagerListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingFilemanagerList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingFilemanagerMkdir

> HostingFilemanagerMkdirResponseContent hostingFilemanagerMkdir(hostingFilemanagerMkdirRequestContent)



Create a directory (including missing parents) inside public_html or private_html (including domains/&lt;domain&gt;/public_html). Args: service_id: Hosting service id to act on. path (string): Directory path relative to home Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingFilemanagerMkdirRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingFilemanagerMkdirRequestContent
    hostingFilemanagerMkdirRequestContent: ...,
  } satisfies HostingFilemanagerMkdirRequest;

  try {
    const data = await api.hostingFilemanagerMkdir(body);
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
| **hostingFilemanagerMkdirRequestContent** | [HostingFilemanagerMkdirRequestContent](HostingFilemanagerMkdirRequestContent.md) |  | |

### Return type

[**HostingFilemanagerMkdirResponseContent**](HostingFilemanagerMkdirResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingFilemanagerMkdir 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingFilemanagerStat

> HostingFilemanagerStatResponseContent hostingFilemanagerStat(hostingFilemanagerStatRequestContent)



Get info about a file or directory inside public_html or private_html (including domains/&lt;domain&gt;/public_html). Args: service_id: Hosting service id to act on. path (string): Path relative to home Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingFilemanagerStatRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingFilemanagerStatRequestContent
    hostingFilemanagerStatRequestContent: ...,
  } satisfies HostingFilemanagerStatRequest;

  try {
    const data = await api.hostingFilemanagerStat(body);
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
| **hostingFilemanagerStatRequestContent** | [HostingFilemanagerStatRequestContent](HostingFilemanagerStatRequestContent.md) |  | |

### Return type

[**HostingFilemanagerStatResponseContent**](HostingFilemanagerStatResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingFilemanagerStat 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingFilemanagerUpload

> HostingFilemanagerUploadResponseContent hostingFilemanagerUpload(hostingFilemanagerUploadRequestContent)



Upload a new static site file (size-capped). Provide text content or base64. Only static files (HTML, CSS, JS, images, fonts, text, JSON, XML, PDF, audio/video) can be uploaded, and only into public_html or private_html (including domains/&lt;domain&gt;/public_html). Hidden files, scripts the server could run, PHP code, server-side includes, and directory-index names (index.*, default.*) are refused; the user uploads those in the HostAfrica panel. Existing files are never overwritten. Args: service_id

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingFilemanagerUploadRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingFilemanagerUploadRequestContent
    hostingFilemanagerUploadRequestContent: ...,
  } satisfies HostingFilemanagerUploadRequest;

  try {
    const data = await api.hostingFilemanagerUpload(body);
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
| **hostingFilemanagerUploadRequestContent** | [HostingFilemanagerUploadRequestContent](HostingFilemanagerUploadRequestContent.md) |  | |

### Return type

[**HostingFilemanagerUploadResponseContent**](HostingFilemanagerUploadResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingFilemanagerUpload 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingPopCreate

> HostingPopCreateResponseContent hostingPopCreate(hostingPopCreateRequestContent)



Create an email (POP) account. Without a password, the account gets a random one that is not returned and the user sets their own in the HostAfrica panel. Reserved addresses (admin, administrator, webmaster, hostmaster, postmaster, abuse, root, security) can only be created in the HostAfrica panel. Args: service_id: Hosting service id to act on. domain (string): Domain name user (string): Local part of the email address quota (integer): Quota in megabytes; 0 for unlimited limit (integer): Option

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingPopCreateRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingPopCreateRequestContent
    hostingPopCreateRequestContent: ...,
  } satisfies HostingPopCreateRequest;

  try {
    const data = await api.hostingPopCreate(body);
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
| **hostingPopCreateRequestContent** | [HostingPopCreateRequestContent](HostingPopCreateRequestContent.md) |  | |

### Return type

[**HostingPopCreateResponseContent**](HostingPopCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingPopCreate 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingPopList

> HostingPopListResponseContent hostingPopList(hostingPopListRequestContent)



List email (POP) accounts for a domain. Args: service_id: Hosting service id to act on. domain (string): Domain name (e.g. example.com) full (boolean): If true, return full_list with quota/usage; otherwise names only Returns: dict: Structured account list (full_list) or API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingPopListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingPopListRequestContent
    hostingPopListRequestContent: ...,
  } satisfies HostingPopListRequest;

  try {
    const data = await api.hostingPopList(body);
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
| **hostingPopListRequestContent** | [HostingPopListRequestContent](HostingPopListRequestContent.md) |  | |

### Return type

[**HostingPopListResponseContent**](HostingPopListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingPopList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingPopModify

> HostingPopModifyResponseContent hostingPopModify(hostingPopModifyRequestContent)



Modify an email account quota or send limit. DirectAdmin requires the quota on every change. To change only the send limit, pass the account\&#39;s current quota from api_pop_list (\&#39;unlimited\&#39; there means 0). Password changes and renames are not available here; the user does both in the HostAfrica panel (S36). Args: service_id: Hosting service id to act on. domain (string): Domain name user (string): Local part quota (string): Quota in megabytes; 0 for unlimited limit (integer): Optional daily send l

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingPopModifyRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingPopModifyRequestContent
    hostingPopModifyRequestContent: ...,
  } satisfies HostingPopModifyRequest;

  try {
    const data = await api.hostingPopModify(body);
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
| **hostingPopModifyRequestContent** | [HostingPopModifyRequestContent](HostingPopModifyRequestContent.md) |  | |

### Return type

[**HostingPopModifyResponseContent**](HostingPopModifyResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingPopModify 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingPopQuota

> HostingPopQuotaResponseContent hostingPopQuota(hostingPopQuotaRequestContent)



Get detailed quota usage for a single email account. Args: service_id: Hosting service id to act on. domain (string): Domain name user (string): Local part of the email address (e.g. bob for bob@domain) Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingPopQuotaRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingPopQuotaRequestContent
    hostingPopQuotaRequestContent: ...,
  } satisfies HostingPopQuotaRequest;

  try {
    const data = await api.hostingPopQuota(body);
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
| **hostingPopQuotaRequestContent** | [HostingPopQuotaRequestContent](HostingPopQuotaRequestContent.md) |  | |

### Return type

[**HostingPopQuotaResponseContent**](HostingPopQuotaResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingPopQuota 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSession

> HostingSessionResponseContent hostingSession(hostingSessionRequestContent)



Get current session info (username, role, and selected domain only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSessionRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSessionRequestContent
    hostingSessionRequestContent: ...,
  } satisfies HostingSessionRequest;

  try {
    const data = await api.hostingSession(body);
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
| **hostingSessionRequestContent** | [HostingSessionRequestContent](HostingSessionRequestContent.md) |  | |

### Return type

[**HostingSessionResponseContent**](HostingSessionResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSession 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSessionState

> HostingSessionStateResponseContent hostingSessionState(hostingSessionStateRequestContent)



Get server state (username, domain, and message/ticket counts only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSessionStateRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSessionStateRequestContent
    hostingSessionStateRequestContent: ...,
  } satisfies HostingSessionStateRequest;

  try {
    const data = await api.hostingSessionState(body);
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
| **hostingSessionStateRequestContent** | [HostingSessionStateRequestContent](HostingSessionStateRequestContent.md) |  | |

### Return type

[**HostingSessionStateResponseContent**](HostingSessionStateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSessionState 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSessionUserConfig

> HostingSessionUserConfigResponseContent hostingSessionUserConfig(hostingSessionUserConfigRequestContent)



Current user config (identity, feature flags, and resource limits only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSessionUserConfigRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSessionUserConfigRequestContent
    hostingSessionUserConfigRequestContent: ...,
  } satisfies HostingSessionUserConfigRequest;

  try {
    const data = await api.hostingSessionUserConfig(body);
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
| **hostingSessionUserConfigRequestContent** | [HostingSessionUserConfigRequestContent](HostingSessionUserConfigRequestContent.md) |  | |

### Return type

[**HostingSessionUserConfigResponseContent**](HostingSessionUserConfigResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSessionUserConfig 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSessionUserUsage

> HostingSessionUserUsageResponseContent hostingSessionUserUsage(hostingSessionUserUsageRequestContent)



Get user\&#39;s usage (quota and limit counters only). Returns: dict: Sanitised API response from DirectAdmin. Args: service_id: Hosting service id to act on.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSessionUserUsageRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSessionUserUsageRequestContent
    hostingSessionUserUsageRequestContent: ...,
  } satisfies HostingSessionUserUsageRequest;

  try {
    const data = await api.hostingSessionUserUsage(body);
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
| **hostingSessionUserUsageRequestContent** | [HostingSessionUserUsageRequestContent](HostingSessionUserUsageRequestContent.md) |  | |

### Return type

[**HostingSessionUserUsageResponseContent**](HostingSessionUserUsageResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSessionUserUsage 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSiteBackupCreate

> HostingSiteBackupCreateResponseContent hostingSiteBackupCreate(hostingSiteBackupCreateRequestContent)



Create a site backup (at most once per 15 minutes per service). Args: service_id: Hosting service id to act on. domain (string): Domain (required by DA) items (array): Backup components to include (domain, subdomain, email, forwarder, autoresponder, vacation, list, emailsettings, ftp, ftpsettings, database). Defaults to all. Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSiteBackupCreateRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSiteBackupCreateRequestContent
    hostingSiteBackupCreateRequestContent: ...,
  } satisfies HostingSiteBackupCreateRequest;

  try {
    const data = await api.hostingSiteBackupCreate(body);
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
| **hostingSiteBackupCreateRequestContent** | [HostingSiteBackupCreateRequestContent](HostingSiteBackupCreateRequestContent.md) |  | |

### Return type

[**HostingSiteBackupCreateResponseContent**](HostingSiteBackupCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSiteBackupCreate 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSiteBackupList

> HostingSiteBackupListResponseContent hostingSiteBackupList(hostingSiteBackupListRequestContent)



List available site backup files for the user. Args: service_id: Hosting service id to act on. domain (string): Domain (required by DA; does not filter the file list) Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSiteBackupListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSiteBackupListRequestContent
    hostingSiteBackupListRequestContent: ...,
  } satisfies HostingSiteBackupListRequest;

  try {
    const data = await api.hostingSiteBackupList(body);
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
| **hostingSiteBackupListRequestContent** | [HostingSiteBackupListRequestContent](HostingSiteBackupListRequestContent.md) |  | |

### Return type

[**HostingSiteBackupListResponseContent**](HostingSiteBackupListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSiteBackupList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSubdomainCreate

> HostingSubdomainCreateResponseContent hostingSubdomainCreate(hostingSubdomainCreateRequestContent)



Create a subdomain. Args: service_id: Hosting service id to act on. domain (string): Parent domain (e.g. example.com) subdomain (string): Subdomain label only (e.g. www, blog) Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSubdomainCreateRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSubdomainCreateRequestContent
    hostingSubdomainCreateRequestContent: ...,
  } satisfies HostingSubdomainCreateRequest;

  try {
    const data = await api.hostingSubdomainCreate(body);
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
| **hostingSubdomainCreateRequestContent** | [HostingSubdomainCreateRequestContent](HostingSubdomainCreateRequestContent.md) |  | |

### Return type

[**HostingSubdomainCreateResponseContent**](HostingSubdomainCreateResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSubdomainCreate 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingSubdomainList

> HostingSubdomainListResponseContent hostingSubdomainList(hostingSubdomainListRequestContent)



List subdomains of one domain on this service. There is no \&#39;all domains\&#39; listing; call once per domain (domains come from api_session / api_session_state &#x60;&#x60;selectedDomain&#x60;&#x60;). Args: service_id: Hosting service id to act on. domain (string): Parent domain on this service (e.g. example.com) Returns: dict: API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingSubdomainListRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingSubdomainListRequestContent
    hostingSubdomainListRequestContent: ...,
  } satisfies HostingSubdomainListRequest;

  try {
    const data = await api.hostingSubdomainList(body);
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
| **hostingSubdomainListRequestContent** | [HostingSubdomainListRequestContent](HostingSubdomainListRequestContent.md) |  | |

### Return type

[**HostingSubdomainListResponseContent**](HostingSubdomainListResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingSubdomainList 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingWordpressLocations

> HostingWordpressLocationsResponseContent hostingWordpressLocations(hostingWordpressLocationsRequestContent)



Returns list of known wordpress installations and potential installation locations. Args: service_id: Hosting service id to act on. domain (string): Filter locations by domain name, sub-domains are not accepted Returns: dict: Sanitised API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingWordpressLocationsRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingWordpressLocationsRequestContent
    hostingWordpressLocationsRequestContent: ...,
  } satisfies HostingWordpressLocationsRequest;

  try {
    const data = await api.hostingWordpressLocations(body);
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
| **hostingWordpressLocationsRequestContent** | [HostingWordpressLocationsRequestContent](HostingWordpressLocationsRequestContent.md) |  | |

### Return type

[**HostingWordpressLocationsResponseContent**](HostingWordpressLocationsResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingWordpressLocations 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingWordpressLocationsLocationIdConfig

> HostingWordpressLocationsLocationIdConfigResponseContent hostingWordpressLocationsLocationIdConfig(hostingWordpressLocationsLocationIdConfigRequestContent)



Retrieve wordpress database configuration for a single installation. Returns database name and table prefix only — never passwords or host/user (L9/S7). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingWordpressLocationsLocationIdConfigRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingWordpressLocationsLocationIdConfigRequestContent
    hostingWordpressLocationsLocationIdConfigRequestContent: ...,
  } satisfies HostingWordpressLocationsLocationIdConfigRequest;

  try {
    const data = await api.hostingWordpressLocationsLocationIdConfig(body);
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
| **hostingWordpressLocationsLocationIdConfigRequestContent** | [HostingWordpressLocationsLocationIdConfigRequestContent](HostingWordpressLocationsLocationIdConfigRequestContent.md) |  | |

### Return type

[**HostingWordpressLocationsLocationIdConfigResponseContent**](HostingWordpressLocationsLocationIdConfigResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingWordpressLocationsLocationIdConfig 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingWordpressLocationsLocationIdOptions

> HostingWordpressLocationsLocationIdOptionsResponseContent hostingWordpressLocationsLocationIdOptions(hostingWordpressLocationsLocationIdOptionsRequestContent)



Retrieve selected wordpress options for a single installation. Returns a small allowlist (blogname, siteurl, home, template, stylesheet) — not the full wp_options dump (L9). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingWordpressLocationsLocationIdOptionsRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingWordpressLocationsLocationIdOptionsRequestContent
    hostingWordpressLocationsLocationIdOptionsRequestContent: ...,
  } satisfies HostingWordpressLocationsLocationIdOptionsRequest;

  try {
    const data = await api.hostingWordpressLocationsLocationIdOptions(body);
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
| **hostingWordpressLocationsLocationIdOptionsRequestContent** | [HostingWordpressLocationsLocationIdOptionsRequestContent](HostingWordpressLocationsLocationIdOptionsRequestContent.md) |  | |

### Return type

[**HostingWordpressLocationsLocationIdOptionsResponseContent**](HostingWordpressLocationsLocationIdOptionsResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingWordpressLocationsLocationIdOptions 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingWordpressLocationsLocationIdUsers

> HostingWordpressLocationsLocationIdUsersResponseContent hostingWordpressLocationsLocationIdUsers(hostingWordpressLocationsLocationIdUsersRequestContent)



Retrieve wordpress user accounts (id, login, roles only — no email/PII). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingWordpressLocationsLocationIdUsersRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingWordpressLocationsLocationIdUsersRequestContent
    hostingWordpressLocationsLocationIdUsersRequestContent: ...,
  } satisfies HostingWordpressLocationsLocationIdUsersRequest;

  try {
    const data = await api.hostingWordpressLocationsLocationIdUsers(body);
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
| **hostingWordpressLocationsLocationIdUsersRequestContent** | [HostingWordpressLocationsLocationIdUsersRequestContent](HostingWordpressLocationsLocationIdUsersRequestContent.md) |  | |

### Return type

[**HostingWordpressLocationsLocationIdUsersResponseContent**](HostingWordpressLocationsLocationIdUsersResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingWordpressLocationsLocationIdUsers 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## hostingWordpressLocationsLocationIdWordpress

> HostingWordpressLocationsLocationIdWordpressResponseContent hostingWordpressLocationsLocationIdWordpress(hostingWordpressLocationsLocationIdWordpressRequestContent)



Retrieve information about a single WordPress installation (public metadata only). Args: service_id: Hosting service id to act on. location_id (string): WordPress location ID Returns: dict: Sanitised API response from DirectAdmin.

### Example

```ts
import {
  Configuration,
  HostingApi,
} from '@hostafrica/ha-sdk-typescript';
import type { HostingWordpressLocationsLocationIdWordpressRequest } from '@hostafrica/ha-sdk-typescript';

async function example() {
  console.log("🚀 Testing @hostafrica/ha-sdk-typescript SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new HostingApi(config);

  const body = {
    // HostingWordpressLocationsLocationIdWordpressRequestContent
    hostingWordpressLocationsLocationIdWordpressRequestContent: ...,
  } satisfies HostingWordpressLocationsLocationIdWordpressRequest;

  try {
    const data = await api.hostingWordpressLocationsLocationIdWordpress(body);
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
| **hostingWordpressLocationsLocationIdWordpressRequestContent** | [HostingWordpressLocationsLocationIdWordpressRequestContent](HostingWordpressLocationsLocationIdWordpressRequestContent.md) |  | |

### Return type

[**HostingWordpressLocationsLocationIdWordpressResponseContent**](HostingWordpressLocationsLocationIdWordpressResponseContent.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | HostingWordpressLocationsLocationIdWordpress 200 response |  -  |
| **400** | BadRequestError 400 response |  -  |
| **401** | UnauthorizedError 401 response |  -  |
| **403** | ForbiddenError 403 response |  -  |
| **422** | ValidationError 422 response |  -  |
| **429** | TooManyRequestsError 429 response |  * Retry-After - Number of seconds to wait before retrying <br>  |
| **500** | InternalServiceError 500 response |  -  |
| **503** | ServiceUnavailableError 503 response |  * Retry-After - Number of seconds to wait before retrying <br>  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

