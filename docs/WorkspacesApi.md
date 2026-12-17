# WorkspacesApi

All URIs are relative to *https://api.gpu.ai/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createWorkspace**](WorkspacesApi.md#createworkspace) | **POST** /workspaces | Create a workspace |
| [**deleteWorkspace**](WorkspacesApi.md#deleteworkspace) | **DELETE** /workspaces/{id} | Delete a workspace |
| [**getWorkspace**](WorkspacesApi.md#getworkspace) | **GET** /workspaces/{id} | Get a workspace |
| [**getWorkspaceTrial**](WorkspacesApi.md#getworkspacetrial) | **GET** /workspaces/trial | Whether this organization\&#39;s first Cloud IDE sessions are free |
| [**listWorkspaceGPUTypes**](WorkspacesApi.md#listworkspacegputypes) | **GET** /workspaces/gpu-types | List the GPUs workspaces can start on now |
| [**listWorkspaceTemplates**](WorkspacesApi.md#listworkspacetemplates) | **GET** /workspace-templates | List workspace templates |
| [**listWorkspaces**](WorkspacesApi.md#listworkspaces) | **GET** /workspaces | List workspaces |
| [**openWorkspace**](WorkspacesApi.md#openworkspace) | **POST** /workspaces/{id}/open | Open a workspace or an app link |
| [**startWorkspace**](WorkspacesApi.md#startworkspace) | **POST** /workspaces/{id}/start | Start a workspace |
| [**stopWorkspace**](WorkspacesApi.md#stopworkspace) | **POST** /workspaces/{id}/stop | Stop a workspace |
| [**updateWorkspace**](WorkspacesApi.md#updateworkspace) | **PATCH** /workspaces/{id} | Change a workspace\&#39;s idle period |



## createWorkspace

> Workspace createWorkspace(workspaceCreate)

Create a workspace

Creates a browser IDE workspace (a VS Code compatible editor, a terminal and JupyterLab) on a GPU machine and starts it. The caller becomes its owner; only the owner can open it. GPU time is billed like an instance while it runs, and its saved folder is billed for storage. Returns 422 &#x60;validation_failed&#x60; for a bad field, 409 &#x60;name_taken&#x60; or &#x60;limit_reached&#x60;, and 409 &#x60;no_capacity&#x60; (with the nearest GPU in stock as &#x60;alternative&#x60;) when no supplier has the GPU now. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { CreateWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // WorkspaceCreate
    workspaceCreate: ...,
  } satisfies CreateWorkspaceRequest;

  try {
    const data = await api.createWorkspace(body);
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
| **workspaceCreate** | [WorkspaceCreate](WorkspaceCreate.md) |  | |

### Return type

[**Workspace**](Workspace.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/problem+json`, `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **403** | &#x60;region_not_supported&#x60; — GPU.ai can\&#39;t provide this service in the caller\&#39;s country or region. Returned only for new spending (launches, deposits, key minting); reading, stopping and deleting resources are never refused, and support stays reachable.  |  -  |
| **201** | Created; starting. |  * GPUAI-Warning -  <br>  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteWorkspace

> deleteWorkspace(id)

Delete a workspace

Deletes the workspace. Its machine is released without saving and its saved folder is deleted. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { DeleteWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // string | The workspace\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteWorkspaceRequest;

  try {
    const data = await api.deleteWorkspace(body);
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
| **id** | `string` | The workspace\&#39;s id. | [Defaults to `undefined`] |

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
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getWorkspace

> Workspace getWorkspace(id)

Get a workspace

Returns one workspace with its recent machines and its GPU and storage cost so far. A deleted workspace stays readable with status &#x60;deleted&#x60; and its final cost; the list leaves it out. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { GetWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // string | The workspace\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetWorkspaceRequest;

  try {
    const data = await api.getWorkspace(body);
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
| **id** | `string` | The workspace\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**Workspace**](Workspace.md)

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


## getWorkspaceTrial

> SoftwareTrial getWorkspaceTrial()

Whether this organization\&#39;s first Cloud IDE sessions are free

Reports the Workspaces free trial for this organization. When the deployment runs one, an organization\&#39;s first Cloud IDE sessions are free up to &#x60;cap_cents&#x60;. What their GPU machines and saved folder storage are billed is credited back to its balance as it is billed, until the credits reach the cap. One trial per organization, for organizations that had not used Workspaces before the trial started. &#x60;enabled&#x60; is false when there is no trial. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { GetWorkspaceTrialRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  try {
    const data = await api.getWorkspaceTrial();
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


## listWorkspaceGPUTypes

> GPUStockList listWorkspaceGPUTypes()

List the GPUs workspaces can start on now

The GPU machines the workspace suppliers can start now, by GPU type and GPUs per machine, in stock first and cheapest first. A create or start on a GPU with nothing in stock is refused with 409 &#x60;no_capacity&#x60;, naming the nearest GPU in stock in &#x60;alternative&#x60;. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { ListWorkspaceGPUTypesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  try {
    const data = await api.listWorkspaceGPUTypes();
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


## listWorkspaceTemplates

> WorkspaceTemplateList listWorkspaceTemplates()

List workspace templates

The starting environments a workspace can be created from, with the Python packages each installs into the workspace. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { ListWorkspaceTemplatesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  try {
    const data = await api.listWorkspaceTemplates();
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

[**WorkspaceTemplateList**](WorkspaceTemplateList.md)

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


## listWorkspaces

> WorkspaceList listWorkspaces()

List workspaces

Lists the organization\&#39;s workspaces with status and cost so far. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { ListWorkspacesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  try {
    const data = await api.listWorkspaces();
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

[**WorkspaceList**](WorkspaceList.md)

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


## openWorkspace

> WorkspaceOpenLink openWorkspace(id, workspaceOpen)

Open a workspace or an app link

Returns a one-time link, valid for two minutes, that logs the owner into the IDE (no port) or into a private app link to &#x60;port&#x60; inside the workspace. Only the workspace\&#39;s owner can open it (403 &#x60;not_owner&#x60;). Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { OpenWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // string | The workspace\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // WorkspaceOpen (optional)
    workspaceOpen: ...,
  } satisfies OpenWorkspaceRequest;

  try {
    const data = await api.openWorkspace(body);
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
| **id** | `string` | The workspace\&#39;s id. | [Defaults to `undefined`] |
| **workspaceOpen** | [WorkspaceOpen](WorkspaceOpen.md) |  | [Optional] |

### Return type

[**WorkspaceOpenLink**](WorkspaceOpenLink.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startWorkspace

> Workspace startWorkspace(id, workspaceStart)

Start a workspace

Starts a stopped workspace with its saved folder. Pass another &#x60;gpu_type&#x60; (or an &#x60;offering_id&#x60;) to switch GPU. Returns 409 &#x60;not_stopped&#x60; unless the workspace is stopped or failed. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { StartWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // string | The workspace\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // WorkspaceStart (optional)
    workspaceStart: ...,
  } satisfies StartWorkspaceRequest;

  try {
    const data = await api.startWorkspace(body);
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
| **id** | `string` | The workspace\&#39;s id. | [Defaults to `undefined`] |
| **workspaceStart** | [WorkspaceStart](WorkspaceStart.md) |  | [Optional] |

### Return type

[**Workspace**](Workspace.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/problem+json`, `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **403** | &#x60;region_not_supported&#x60; — GPU.ai can\&#39;t provide this service in the caller\&#39;s country or region. Returned only for new spending (launches, deposits, key minting); reading, stopping and deleting resources are never refused, and support stays reachable.  |  -  |
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## stopWorkspace

> Workspace stopWorkspace(id)

Stop a workspace

Saves the workspace folder (including Python packages installed into it) and releases the machine, which stops its GPU billing. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { StopWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // string | The workspace\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies StopWorkspaceRequest;

  try {
    const data = await api.stopWorkspace(body);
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
| **id** | `string` | The workspace\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**Workspace**](Workspace.md)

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


## updateWorkspace

> Workspace updateWorkspace(id, workspaceUpdate)

Change a workspace\&#39;s idle period

Sets &#x60;idle_timeout&#x60;, the seconds without use after which the workspace saves and stops. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  WorkspacesApi,
} from '@gpuai/sdk';
import type { UpdateWorkspaceRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new WorkspacesApi(config);

  const body = {
    // string | The workspace\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // WorkspaceUpdate
    workspaceUpdate: ...,
  } satisfies UpdateWorkspaceRequest;

  try {
    const data = await api.updateWorkspace(body);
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
| **id** | `string` | The workspace\&#39;s id. | [Defaults to `undefined`] |
| **workspaceUpdate** | [WorkspaceUpdate](WorkspaceUpdate.md) |  | |

### Return type

[**Workspace**](Workspace.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

