# SandboxesApi

All URIs are relative to *https://api.gpu.ai/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**cancelSandboxExec**](SandboxesApi.md#cancelsandboxexec) | **POST** /sandboxes/{id}/execs/{exec_id}/cancel | Cancel a command |
| [**closeSandboxPort**](SandboxesApi.md#closesandboxport) | **DELETE** /sandboxes/{id}/ports/{port} | Close a sandbox port |
| [**createSandbox**](SandboxesApi.md#createsandbox) | **POST** /sandboxes | Create a sandbox |
| [**downloadSandboxFile**](SandboxesApi.md#downloadsandboxfile) | **GET** /sandboxes/{id}/files/content | Download a file from a sandbox |
| [**execSandbox**](SandboxesApi.md#execsandbox) | **POST** /sandboxes/{id}/exec | Run a command or Python code |
| [**getSandbox**](SandboxesApi.md#getsandbox) | **GET** /sandboxes/{id} | Get a sandbox |
| [**getSandboxExec**](SandboxesApi.md#getsandboxexec) | **GET** /sandboxes/{id}/execs/{exec_id} | Get a command |
| [**getSandboxExecOutput**](SandboxesApi.md#getsandboxexecoutput) | **GET** /sandboxes/{id}/execs/{exec_id}/output | Read a command\&#39;s output |
| [**getSandboxLimits**](SandboxesApi.md#getsandboxlimits) | **GET** /sandboxes/limits | Get sandbox limits |
| [**getSandboxTrial**](SandboxesApi.md#getsandboxtrial) | **GET** /sandboxes/trial | Whether this organization\&#39;s first sandboxes are free |
| [**listSandboxExecs**](SandboxesApi.md#listsandboxexecs) | **GET** /sandboxes/{id}/execs | List a sandbox\&#39;s commands |
| [**listSandboxFiles**](SandboxesApi.md#listsandboxfiles) | **GET** /sandboxes/{id}/files | List files in a sandbox |
| [**listSandboxGPUTypes**](SandboxesApi.md#listsandboxgputypes) | **GET** /sandboxes/gpu-types | List GPU types for sandboxes |
| [**listSandboxPorts**](SandboxesApi.md#listsandboxports) | **GET** /sandboxes/{id}/ports | List a sandbox\&#39;s open ports |
| [**listSandboxes**](SandboxesApi.md#listsandboxes) | **GET** /sandboxes | List sandboxes |
| [**openSandboxPort**](SandboxesApi.md#opensandboxport) | **POST** /sandboxes/{id}/ports | Open a port as a private link |
| [**terminateSandbox**](SandboxesApi.md#terminatesandbox) | **DELETE** /sandboxes/{id} | Terminate a sandbox |
| [**uploadSandboxFile**](SandboxesApi.md#uploadsandboxfile) | **PUT** /sandboxes/{id}/files/content | Upload a file to a sandbox |



## cancelSandboxExec

> SandboxExec cancelSandboxExec(id, execId)

Cancel a command

Stops a command and every process it started. A command that has already ended is returned unchanged. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { CancelSandboxExecRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The command\'s id.
    execId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies CancelSandboxExecRequest;

  try {
    const data = await api.cancelSandboxExec(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **execId** | `string` | The command\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**SandboxExec**](SandboxExec.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The command. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## closeSandboxPort

> closeSandboxPort(id, port)

Close a sandbox port

Closes the port\&#39;s private link. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { CloseSandboxPortRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | The port.
    port: 56,
  } satisfies CloseSandboxPortRequest;

  try {
    const data = await api.closeSandboxPort(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **port** | `number` | The port. | [Defaults to `undefined`] |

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
| **204** | Closed. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createSandbox

> Sandbox createSandbox(sandboxCreate, idempotencyKey)

Create a sandbox

Creates a sandbox: one container with its own GPU machine, for an agent or a program to run commands and code in. Returns at once with status &#x60;queued&#x60; (waiting for a machine) or &#x60;starting&#x60; (a warm machine was free); read the sandbox with &#x60;wait&#x60; until it is &#x60;running&#x60;. With the default image on a GPU type that has a warm machine free it runs in seconds; otherwise a machine is started for it, which takes the usual launch time. GPU time is billed per second from &#x60;billing_started_at&#x60; (when a ready machine is assigned) until the sandbox ends, with a minimum charge of &#x60;min_billed_seconds&#x60; (in the sandbox limits; three minutes by default) for a sandbox that reached running. Returns 422 &#x60;validation_failed&#x60; for a bad field, 402 &#x60;insufficient_balance&#x60;, 402 &#x60;quota_exceeded&#x60; when one of the organization\&#39;s limits for new machines applies (a spending limit, the hourly spend cap of a new account, or the free credit\&#39;s one machine at a time), 403 &#x60;org_frozen&#x60; for a frozen organization, 409 &#x60;limit_reached&#x60; at the organization\&#39;s limit of sandboxes at once, and 409 &#x60;no_capacity&#x60; (with the nearest GPU in stock as &#x60;alternative&#x60;) when no machine of the GPU type is available. With &#x60;mounts&#x60;, it returns 422 &#x60;mounts_unavailable&#x60; when Storage is not enabled for the organization, 422 &#x60;validation_failed&#x60; for a bucket that is not the organization\&#39;s or a path that is not allowed, and 403 &#x60;storage_restricted&#x60; when the account cannot use Storage now. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { CreateSandboxRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // SandboxCreate
    sandboxCreate: ...,
    // string (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies CreateSandboxRequest;

  try {
    const data = await api.createSandbox(body);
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
| **sandboxCreate** | [SandboxCreate](SandboxCreate.md) |  | |
| **idempotencyKey** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

[**Sandbox**](Sandbox.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created; queued or starting. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## downloadSandboxFile

> Blob downloadSandboxFile(id, path)

Download a file from a sandbox

Returns the file\&#39;s bytes. Returns 404 &#x60;file_not_found&#x60;, 422 &#x60;file_is_directory&#x60; and 413 &#x60;file_too_large&#x60; (the limit is &#x60;max_file_bytes&#x60; in the sandbox limits). Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { DownloadSandboxFileRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The file\'s path. A relative path is under the working directory (`/workspace`).
    path: path_example,
  } satisfies DownloadSandboxFileRequest;

  try {
    const data = await api.downloadSandboxFile(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | The file\&#39;s path. A relative path is under the working directory (&#x60;/workspace&#x60;). | [Defaults to `undefined`] |

### Return type

**Blob**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/octet-stream`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The file. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## execSandbox

> SandboxExec execSandbox(id, sandboxExecRequest, idempotencyKey)

Run a command or Python code

Runs a command, a line of shell, or Python code in the sandbox. Give exactly one of &#x60;command&#x60;, &#x60;shell&#x60; and &#x60;code&#x60;. With &#x60;wait&#x60;, the request is held until the command ends (30 seconds at most) and the answer carries its exit code, &#x60;stdout&#x60; and &#x60;stderr&#x60;; a command still running after that is returned as &#x60;running&#x60;, to follow with the output route. Returns 409 &#x60;not_running&#x60; unless the sandbox is running. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { ExecSandboxRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SandboxExecRequest
    sandboxExecRequest: ...,
    // string (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies ExecSandboxRequest;

  try {
    const data = await api.execSandbox(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **sandboxExecRequest** | [SandboxExecRequest](SandboxExecRequest.md) |  | |
| **idempotencyKey** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

[**SandboxExec**](SandboxExec.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The command, ended or still running. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSandbox

> Sandbox getSandbox(id, wait)

Get a sandbox

Returns one sandbox with its status and its cost so far. With &#x60;wait&#x60;, the request is held while the sandbox is &#x60;queued&#x60; or &#x60;starting&#x60;, so a client waits for &#x60;running&#x60; on one request instead of polling. An ended sandbox stays readable with its final cost. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { GetSandboxRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Seconds to hold the request while the sandbox is queued or starting. (optional)
    wait: 56,
  } satisfies GetSandboxRequest;

  try {
    const data = await api.getSandbox(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **wait** | `number` | Seconds to hold the request while the sandbox is queued or starting. | [Optional] [Defaults to `undefined`] |

### Return type

[**Sandbox**](Sandbox.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSandboxExec

> SandboxExec getSandboxExec(id, execId, wait)

Get a command

Returns one command. Once it has ended the answer carries its exit code, &#x60;stdout&#x60; and &#x60;stderr&#x60;. With &#x60;wait&#x60;, the request is held until the command ends. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { GetSandboxExecRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The command\'s id.
    execId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Seconds to hold the request until the command ends. (optional)
    wait: 56,
  } satisfies GetSandboxExecRequest;

  try {
    const data = await api.getSandboxExec(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **execId** | `string` | The command\&#39;s id. | [Defaults to `undefined`] |
| **wait** | `number` | Seconds to hold the request until the command ends. | [Optional] [Defaults to `undefined`] |

### Return type

[**SandboxExec**](SandboxExec.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSandboxExecOutput

> SandboxExecOutput getSandboxExecOutput(id, execId, after, wait)

Read a command\&#39;s output

Returns the command\&#39;s stdout and stderr after &#x60;after&#x60;, in order. With &#x60;wait&#x60;, the request is held until there is new output or the command ends, which is how a client streams a running command: read in a loop, passing the returned &#x60;next&#x60; as &#x60;after&#x60;, until &#x60;done&#x60; is true. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { GetSandboxExecOutputRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The command\'s id.
    execId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Return output after this cursor. Omit to read from the start. (optional)
    after: 789,
    // number | Seconds to hold the request until there is new output or the command ends. (optional)
    wait: 56,
  } satisfies GetSandboxExecOutputRequest;

  try {
    const data = await api.getSandboxExecOutput(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **execId** | `string` | The command\&#39;s id. | [Defaults to `undefined`] |
| **after** | `number` | Return output after this cursor. Omit to read from the start. | [Optional] [Defaults to `undefined`] |
| **wait** | `number` | Seconds to hold the request until there is new output or the command ends. | [Optional] [Defaults to `undefined`] |

### Return type

[**SandboxExecOutput**](SandboxExecOutput.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSandboxLimits

> SandboxLimits getSandboxLimits()

Get sandbox limits

Returns the limits and defaults in force for the organization: the default image, the default idle timeout and maximum lifetime, how many sandboxes it may have at once, the largest file and output kept, and the GPU types with a warm machine ready. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { GetSandboxLimitsRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  try {
    const data = await api.getSandboxLimits();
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

[**SandboxLimits**](SandboxLimits.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getSandboxTrial

> SoftwareTrial getSandboxTrial()

Whether this organization\&#39;s first sandboxes are free

Reports the Sandboxes free trial for this organization. When the deployment runs one, the GPU time of an organization\&#39;s first sandboxes is credited back to its balance as it is billed, up to &#x60;cap_cents&#x60;. The trial covers one sandbox at a time, on one of the cheapest GPU types, for a short lifetime; such a sandbox is marked &#x60;trial&#x60;. One trial per organization, for organizations that had not used sandboxes before the trial started. &#x60;enabled&#x60; is false when there is no trial. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { GetSandboxTrialRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  try {
    const data = await api.getSandboxTrial();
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


## listSandboxExecs

> SandboxExecList listSandboxExecs(id, limit)

List a sandbox\&#39;s commands

Lists the commands run in the sandbox, newest first, without their output. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { ListSandboxExecsRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number (optional)
    limit: 56,
  } satisfies ListSandboxExecsRequest;

  try {
    const data = await api.listSandboxExecs(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **limit** | `number` |  | [Optional] [Defaults to `50`] |

### Return type

[**SandboxExecList**](SandboxExecList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSandboxFiles

> SandboxFileList listSandboxFiles(id, path)

List files in a sandbox

Lists a directory in the sandbox, sorted by name. A relative &#x60;path&#x60; is under the working directory (&#x60;/workspace&#x60;); omitted, it lists the working directory. Returns 404 &#x60;file_not_found&#x60; and 422 &#x60;file_not_a_directory&#x60;. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { ListSandboxFilesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The directory to list. Defaults to the working directory. (optional)
    path: path_example,
  } satisfies ListSandboxFilesRequest;

  try {
    const data = await api.listSandboxFiles(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | The directory to list. Defaults to the working directory. | [Optional] [Defaults to `undefined`] |

### Return type

[**SandboxFileList**](SandboxFileList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSandboxGPUTypes

> GPUStockList listSandboxGPUTypes()

List GPU types for sandboxes

Lists the GPU machines a sandbox can start on now, cheapest in stock first, with the price per hour. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { ListSandboxGPUTypesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  try {
    const data = await api.listSandboxGPUTypes();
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

[**GPUStockList**](GPUStockList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSandboxPorts

> SandboxPortList listSandboxPorts(id)

List a sandbox\&#39;s open ports

Lists the ports opened as private links. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { ListSandboxPortsRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ListSandboxPortsRequest;

  try {
    const data = await api.listSandboxPorts(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**SandboxPortList**](SandboxPortList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listSandboxes

> SandboxList listSandboxes(status, limit)

List sandboxes

Lists the organization\&#39;s sandboxes, newest first, with status and cost so far. By default only the sandboxes that have not ended; &#x60;status&#x3D;all&#x60; includes the ended ones. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { ListSandboxesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // 'live' | 'all' | `live` lists sandboxes that have not ended; `all` includes the ended ones. (optional)
    status: status_example,
    // number (optional)
    limit: 56,
  } satisfies ListSandboxesRequest;

  try {
    const data = await api.listSandboxes(body);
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
| **status** | `live`, `all` | &#x60;live&#x60; lists sandboxes that have not ended; &#x60;all&#x60; includes the ended ones. | [Optional] [Defaults to `&#39;live&#39;`] [Enum: live, all] |
| **limit** | `number` |  | [Optional] [Defaults to `100`] |

### Return type

[**SandboxList**](SandboxList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## openSandboxPort

> SandboxPort openSandboxPort(id, sandboxPortOpen)

Open a port as a private link

Opens a port of the sandbox as a private link: an HTTPS address with an unguessable name that forwards to an HTTP server listening on that port in the sandbox. Anyone who has the link can reach the port, so keep it as you would a password. Opening a port that is already open returns the same link. The link stops working when the port is closed or the sandbox ends. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { OpenSandboxPortRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // SandboxPortOpen
    sandboxPortOpen: ...,
  } satisfies OpenSandboxPortRequest;

  try {
    const data = await api.openSandboxPort(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **sandboxPortOpen** | [SandboxPortOpen](SandboxPortOpen.md) |  | |

### Return type

[**SandboxPort**](SandboxPort.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The port and its link. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## terminateSandbox

> Sandbox terminateSandbox(id)

Terminate a sandbox

Ends the sandbox. Its commands stop, its machine is destroyed with everything on it, and its billing stops; the sandbox reads &#x60;terminating&#x60; for the moments that takes and &#x60;terminated&#x60; after. Terminating a sandbox that has already ended returns it unchanged. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { TerminateSandboxRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies TerminateSandboxRequest;

  try {
    const data = await api.terminateSandbox(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**Sandbox**](Sandbox.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The sandbox, terminating or terminated. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## uploadSandboxFile

> SandboxFileWritten uploadSandboxFile(id, path, body)

Upload a file to a sandbox

Writes the request body to the file. Parent directories are created and an existing file is replaced. Returns 413 &#x60;file_too_large&#x60; over &#x60;max_file_bytes&#x60;, 422 &#x60;file_is_directory&#x60;, and 429 &#x60;too_many_uploads&#x60; (with &#x60;Retry-After&#x60;) when the organization already has two uploads in progress or the server is holding all the upload data it will; try again shortly. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  SandboxesApi,
} from '@gpuai/sdk';
import type { UploadSandboxFileRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new SandboxesApi(config);

  const body = {
    // string | The sandbox\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The file\'s path. A relative path is under the working directory (`/workspace`).
    path: path_example,
    // Blob
    body: BINARY_DATA_HERE,
  } satisfies UploadSandboxFileRequest;

  try {
    const data = await api.uploadSandboxFile(body);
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
| **id** | `string` | The sandbox\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | The file\&#39;s path. A relative path is under the working directory (&#x60;/workspace&#x60;). | [Defaults to `undefined`] |
| **body** | `Blob` |  | |

### Return type

[**SandboxFileWritten**](SandboxFileWritten.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/octet-stream`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Written. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

