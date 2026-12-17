# StorageApi

All URIs are relative to *https://api.gpu.ai/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createStorageBucket**](StorageApi.md#createstoragebucketoperation) | **POST** /storage/buckets | Create a bucket |
| [**createStorageKey**](StorageApi.md#createstoragekey) | **POST** /storage/keys | Create an access key |
| [**createStorageMount**](StorageApi.md#createstoragemountoperation) | **POST** /storage/mounts | Mount a bucket as a shared folder |
| [**deleteStorageBucket**](StorageApi.md#deletestoragebucket) | **DELETE** /storage/buckets/{name} | Delete a bucket |
| [**deleteStorageMount**](StorageApi.md#deletestoragemount) | **DELETE** /storage/mounts/{id} | Detach a shared folder |
| [**getStorage**](StorageApi.md#getstorage) | **GET** /storage | Get the storage endpoint, prices, and usage |
| [**getStorageBucket**](StorageApi.md#getstoragebucket) | **GET** /storage/buckets/{name} | Get a bucket |
| [**getStorageMountScript**](StorageApi.md#getstoragemountscript) | **GET** /storage/mount-script | Fetch the shared folder install script (machine side) |
| [**getStorageTrial**](StorageApi.md#getstoragetrial) | **GET** /storage/trial | Whether this organization\&#39;s first storage is free |
| [**getStorageUsage**](StorageApi.md#getstorageusage) | **GET** /storage/usage | Get storage usage and charges |
| [**listStorageBuckets**](StorageApi.md#liststoragebuckets) | **GET** /storage/buckets | List buckets |
| [**listStorageKeys**](StorageApi.md#liststoragekeys) | **GET** /storage/keys | List access keys |
| [**listStorageMounts**](StorageApi.md#liststoragemounts) | **GET** /storage/mounts | List shared folders |
| [**revokeStorageKey**](StorageApi.md#revokestoragekey) | **DELETE** /storage/keys/{id} | Revoke an access key |
| [**shareStorageObject**](StorageApi.md#sharestorageobject) | **POST** /storage/buckets/{name}/share | Create a download link that expires |



## createStorageBucket

> StorageBucket createStorageBucket(createStorageBucketRequest)

Create a bucket

Creates a bucket. The name is 3 to 63 characters of lowercase letters, digits, and hyphens, starting and ending with a letter or a digit, with no dots, no two hyphens in a row, and no &#x60;xn-&#x60; prefix. Bucket names are shared by all accounts. Returns 422 &#x60;storage_invalid_name&#x60; for a bad name, 409 &#x60;storage_bucket_exists&#x60; when any account already has a bucket of that name, 409 &#x60;storage_bucket_limit&#x60; at the organization\&#39;s maximum number of buckets (&#x60;max_buckets&#x60; of GET /storage), and 403 &#x60;storage_restricted&#x60; while the account balance is at or below zero, unless &#x60;balance_rule&#x60; is &#x60;none&#x60;. Any positive balance opens Storage, whatever funded it: a card, a crypto deposit, or credit. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { CreateStorageBucketOperationRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // CreateStorageBucketRequest
    createStorageBucketRequest: ...,
  } satisfies CreateStorageBucketOperationRequest;

  try {
    const data = await api.createStorageBucket(body);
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
| **createStorageBucketRequest** | [CreateStorageBucketRequest](CreateStorageBucketRequest.md) |  | |

### Return type

[**StorageBucket**](StorageBucket.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **409** | Error response (RFC 7807) |  -  |
| **422** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createStorageKey

> CreatedStorageAccessKey createStorageKey(createStorageAccessKeyRequest)

Create an access key

Creates an S3 access key limited to the named &#x60;buckets&#x60;, or to every bucket of the organization with &#x60;all_buckets&#x60; (including buckets created later). &#x60;permission&#x60; is &#x60;read_only&#x60; (list and download) or &#x60;read_write&#x60; (also upload and delete). Give &#x60;buckets&#x60; or &#x60;all_buckets&#x60;, not both. &#x60;name&#x60; is required and at most 80 characters. &#x60;expires_in&#x60; makes the key stop working after that many seconds (at most 10 years). The response is the only one that carries &#x60;secret_access_key&#x60;: store it then, because it cannot be read again. It is sent with &#x60;Cache-Control: no-store&#x60;. Returns 422 &#x60;validation_failed&#x60; for a bad field, 404 &#x60;storage_bucket_not_found&#x60; when a named bucket does not exist, 403 &#x60;storage_admin_required&#x60; when &#x60;all_buckets&#x60; is asked for by someone who is not an organization admin. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { CreateStorageKeyRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // CreateStorageAccessKeyRequest
    createStorageAccessKeyRequest: ...,
  } satisfies CreateStorageKeyRequest;

  try {
    const data = await api.createStorageKey(body);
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
| **createStorageAccessKeyRequest** | [CreateStorageAccessKeyRequest](CreateStorageAccessKeyRequest.md) |  | |

### Return type

[**CreatedStorageAccessKey**](CreatedStorageAccessKey.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created. The secret is in this response only. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **422** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createStorageMount

> CreatedStorageMount createStorageMount(createStorageMountRequest)

Mount a bucket as a shared folder

Attaches a bucket to an instance, a cluster, or a workspace as a folder (&#x60;path&#x60;, by default the &#x60;mount_default_root&#x60; of GET /storage followed by the bucket name). Every machine that mounts the bucket sees the same files, and the files are the bucket\&#39;s objects. The machines of a cluster or a workspace pick the folder up themselves within about 15 seconds. For an instance the response carries &#x60;install_command&#x60;, a command to run on the machine once, as root, before &#x60;install_expires_at&#x60; (30 minutes); the &#x60;gpu&#x60; CLI runs it over SSH. It is sent with &#x60;Cache-Control: no-store&#x60;. Posting the same bucket, target, path, and &#x60;read_only&#x60; again returns the existing mount with a fresh &#x60;install_command&#x60;, which replaces the earlier one. A target holds at most 8 shared folders, none inside another, the path must be an empty folder or not exist, and on a cluster it must be under the &#x60;mount_default_root&#x60;. Returns 422 &#x60;storage_mount_unsupported&#x60; when the target cannot mount a folder while it runs, with the reason and what to do instead in &#x60;detail&#x60;: the instance is not a virtual machine with root access, the instance runs the Certified Image or a custom image (attach at launch instead), the workspace is running in a container (stop it, attach, start it), or the cluster or workspace runs an agent from before shared folders. Returns 404 &#x60;storage_bucket_not_found&#x60; when the bucket does not exist, and 422 &#x60;validation_failed&#x60; for a bad path or when the target does not exist or is no longer running. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { CreateStorageMountOperationRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // CreateStorageMountRequest
    createStorageMountRequest: ...,
  } satisfies CreateStorageMountOperationRequest;

  try {
    const data = await api.createStorageMount(body);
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
| **createStorageMountRequest** | [CreateStorageMountRequest](CreateStorageMountRequest.md) |  | |

### Return type

[**CreatedStorageMount**](CreatedStorageMount.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Attached. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **422** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteStorageBucket

> deleteStorageBucket(name, force)

Delete a bucket

Deletes a bucket. A bucket that still holds objects is refused with 409 &#x60;storage_bucket_not_empty&#x60; unless &#x60;force&#x3D;true&#x60;, which deletes every object in it too and cannot be undone. Only an organization admin may delete a bucket that holds objects: for anyone else that request is 403 &#x60;storage_admin_required&#x60;. Deleting a bucket detaches it from the machines that mount it, ends its download links, and stops its charges at once, after a final charge up to the moment of deletion. The name is free again right away. Returns 404 &#x60;storage_bucket_not_found&#x60; when the organization has no bucket of that name. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { DeleteStorageBucketRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // string | The bucket\'s name.
    name: name_example,
    // boolean | Also delete every object in the bucket. Only the literal `true` turns it on. (optional)
    force: true,
  } satisfies DeleteStorageBucketRequest;

  try {
    const data = await api.deleteStorageBucket(body);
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
| **name** | `string` | The bucket\&#39;s name. | [Defaults to `undefined`] |
| **force** | `boolean` | Also delete every object in the bucket. Only the literal &#x60;true&#x60; turns it on. | [Optional] [Defaults to `false`] |

### Return type

`void` (Empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Deleted. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **409** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteStorageMount

> deleteStorageMount(id)

Detach a shared folder

Detaches the shared folder and revokes the access the machine was given to the bucket, which takes effect within about 15 seconds. A cluster or a workspace also removes the folder from its machines. On an instance the folder stays in place without access until the machine is terminated or a later &#x60;install_command&#x60; for it runs. The bucket and its objects are not touched. Returns 404 &#x60;storage_mount_not_found&#x60; when the organization has no such mount. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { DeleteStorageMountRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // string | The mount\'s `id` (a UUID).
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteStorageMountRequest;

  try {
    const data = await api.deleteStorageMount(body);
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
| **id** | `string` | The mount\&#39;s &#x60;id&#x60; (a UUID). | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Detached. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStorage

> StorageInfo getStorage()

Get the storage endpoint, prices, and usage

Returns what S3 tools need to reach the organization\&#39;s buckets (the endpoint URL and the region to sign with), the price per GB month, per GB of data transfer out, and per 1,000 requests, the account limit and how much of it is used, and whether storage is restricted for the account right now (&#x60;restricted&#x60;, with &#x60;restricted_reason&#x60; &#x60;balance&#x60; or &#x60;limit&#x60;), and when the buckets of an account that stays at or below a zero balance will be deleted (&#x60;unpaid_delete_at&#x60;). Every Storage route returns 404 where Storage is not enabled for the deployment or the account, the same 404 as a path that does not exist. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { GetStorageRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  try {
    const data = await api.getStorage();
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

[**StorageInfo**](StorageInfo.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStorageBucket

> StorageBucket getStorageBucket(name, refresh)

Get a bucket

Returns one bucket with its measured size, object count, and cost this month. With &#x60;refresh&#x3D;true&#x60; the bucket is measured first, so the size is current; that can take a while for a bucket with many objects. Returns 404 &#x60;storage_bucket_not_found&#x60; when the organization has no bucket of that name. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { GetStorageBucketRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // string | The bucket\'s name.
    name: name_example,
    // boolean | Measure the bucket before answering. Only the literal `true` turns it on. (optional)
    refresh: true,
  } satisfies GetStorageBucketRequest;

  try {
    const data = await api.getStorageBucket(body);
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
| **name** | `string` | The bucket\&#39;s name. | [Defaults to `undefined`] |
| **refresh** | `boolean` | Measure the bucket before answering. Only the literal &#x60;true&#x60; turns it on. | [Optional] [Defaults to `false`] |

### Return type

[**StorageBucket**](StorageBucket.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStorageMountScript

> string getStorageMountScript()

Fetch the shared folder install script (machine side)

Called by the &#x60;install_command&#x60; of POST /storage/mounts, on the machine. It exchanges the one time attach token that command carries (&#x60;gsm_...&#x60;) for the shell script that sets up every shared folder attached to that instance. The token is sent as &#x60;Authorization: Bearer &lt;token&gt;&#x60;, works once, and expires at &#x60;install_expires_at&#x60;. API keys are not accepted here, and API clients have no use for this route. Returns 401 &#x60;unauthenticated&#x60; without a bearer token and 404 &#x60;storage_mount_not_found&#x60; for a token that was already used, has expired, or is not an attach token.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { GetStorageMountScriptRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const api = new StorageApi();

  try {
    const data = await api.getStorageMountScript();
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

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/x-shellscript`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The install script, a POSIX shell script to run as root. Sent with &#x60;Cache-Control: no-store&#x60;, because it carries the folder\&#39;s access key. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStorageTrial

> SoftwareTrial getStorageTrial()

Whether this organization\&#39;s first storage is free

Reports the Storage free trial for this organization. When the deployment runs one, what an organization\&#39;s first buckets are charged (storage, requests and data transfer out) is credited back to its balance as it is charged, up to &#x60;cap_cents&#x60;. Share links still need a card or crypto deposit. One trial per organization, for organizations that had no bucket before the trial started. &#x60;enabled&#x60; is false when there is no trial. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { GetStorageTrialRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  try {
    const data = await api.getStorageTrial();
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

[**SoftwareTrial**](SoftwareTrial.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getStorageUsage

> StorageUsage getStorageUsage(period)

Get storage usage and charges

Returns what storage cost in a period: totals, and per bucket its size, storage charge, and data transfer out and requests with their charge (charged together, at most once an hour). Buckets deleted during the period are included, with &#x60;deleted_at&#x60; set and &#x60;size_bytes&#x60; 0. Returns 422 &#x60;validation_failed&#x60; for a period that is not one of the accepted values or is a month in the future. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { GetStorageUsageRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // string | The period to report: `current_month`, `last_month`, `last_7d`, `last_30d`, `last_90d`, `last_12m`, or one calendar month as `YYYY-MM` (UTC). (optional)
    period: period_example,
  } satisfies GetStorageUsageRequest;

  try {
    const data = await api.getStorageUsage(body);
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
| **period** | `string` | The period to report: &#x60;current_month&#x60;, &#x60;last_month&#x60;, &#x60;last_7d&#x60;, &#x60;last_30d&#x60;, &#x60;last_90d&#x60;, &#x60;last_12m&#x60;, or one calendar month as &#x60;YYYY-MM&#x60; (UTC). | [Optional] [Defaults to `&#39;current_month&#39;`] |

### Return type

[**StorageUsage**](StorageUsage.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **422** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listStorageBuckets

> StorageBucketList listStorageBuckets()

List buckets

Lists the organization\&#39;s buckets with their measured size, object count, and cost this month. A bucket is measured about a minute after it is written to and every few hours otherwise, so a recent upload can take a little while to show. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { ListStorageBucketsRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  try {
    const data = await api.listStorageBuckets();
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

[**StorageBucketList**](StorageBucketList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listStorageKeys

> StorageAccessKeyList listStorageKeys()

List access keys

Lists the organization\&#39;s S3 access keys with their permission, the buckets each can reach, and when each was last used. Secrets are never returned here. Keys that GPU.ai creates for shared folders and for download links are not listed. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { ListStorageKeysRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  try {
    const data = await api.listStorageKeys();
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

[**StorageAccessKeyList**](StorageAccessKeyList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listStorageMounts

> StorageMountList listStorageMounts()

List shared folders

Lists the buckets attached to instances, clusters, and workspaces as shared folders. Requires the &#x60;storage:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { ListStorageMountsRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  try {
    const data = await api.listStorageMounts();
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

[**StorageMountList**](StorageMountList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## revokeStorageKey

> revokeStorageKey(id)

Revoke an access key

Revokes the access key. Requests signed with it are refused within about 15 seconds. This cannot be undone. Returns 404 &#x60;storage_key_not_found&#x60; when the organization has no such key or it was already revoked. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { RevokeStorageKeyRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // string | The access key\'s `id` (a UUID), not its access key ID.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies RevokeStorageKeyRequest;

  try {
    const data = await api.revokeStorageKey(body);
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
| **id** | `string` | The access key\&#39;s &#x60;id&#x60; (a UUID), not its access key ID. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Revoked. |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## shareStorageObject

> StorageShareLink shareStorageObject(name, storageShareRequest)

Create a download link that expires

Returns a link that downloads one object without an access key and stops working after &#x60;expires_in&#x60; seconds (one hour by default, 7 days at most). Anyone with the link can download that object until then. The object is not checked: a link for a key that does not exist is returned and answers 404 when opened. Returns 404 &#x60;storage_bucket_not_found&#x60; when the bucket does not exist, 422 &#x60;validation_failed&#x60; for a missing &#x60;key&#x60; or an &#x60;expires_in&#x60; out of range, and 403 &#x60;storage_restricted&#x60; when the account has never made a card or crypto deposit. Share links need one. Requires the &#x60;storage:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  StorageApi,
} from '@gpuai/sdk';
import type { ShareStorageObjectRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new StorageApi(config);

  const body = {
    // string | The bucket\'s name.
    name: name_example,
    // StorageShareRequest
    storageShareRequest: ...,
  } satisfies ShareStorageObjectRequest;

  try {
    const data = await api.shareStorageObject(body);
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
| **name** | `string` | The bucket\&#39;s name. | [Defaults to `undefined`] |
| **storageShareRequest** | [StorageShareRequest](StorageShareRequest.md) |  | |

### Return type

[**StorageShareLink**](StorageShareLink.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Error response (RFC 7807) |  -  |
| **403** | Error response (RFC 7807) |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **422** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

