# ClustersApi

All URIs are relative to *https://api.gpu.ai/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**createCluster**](ClustersApi.md#createcluster) | **POST** /clusters | Create a cluster |
| [**deleteCluster**](ClustersApi.md#deletecluster) | **DELETE** /clusters/{id} | Delete a cluster |
| [**deleteClusterQueue**](ClustersApi.md#deleteclusterqueue) | **DELETE** /clusters/{id}/queues/{name} | Delete a scheduler queue |
| [**getCluster**](ClustersApi.md#getcluster) | **GET** /clusters/{id} | Get a cluster |
| [**getClusterGPUMetrics**](ClustersApi.md#getclustergpumetrics) | **GET** /clusters/{id}/gpu-metrics | Read the GPU metrics of a cluster |
| [**getClusterKubeconfig**](ClustersApi.md#getclusterkubeconfig) | **GET** /clusters/{id}/kubeconfig | Get a kubeconfig for a cluster |
| [**getClusterTrial**](ClustersApi.md#getclustertrial) | **GET** /clusters/trial | Whether this organization\&#39;s first Ray clusters are free |
| [**kubernetesProxyGet**](ClustersApi.md#kubernetesproxyget) | **GET** /clusters/{id}/kubernetes/{path} | Kubernetes API (GET) |
| [**kubernetesProxyPost**](ClustersApi.md#kubernetesproxypost) | **POST** /clusters/{id}/kubernetes/{path} | Kubernetes API (POST) |
| [**listClusterGPUTypes**](ClustersApi.md#listclustergputypes) | **GET** /clusters/gpu-types | List the machines clusters can start now |
| [**listClusterQueues**](ClustersApi.md#listclusterqueues) | **GET** /clusters/{id}/queues | List a cluster\&#39;s scheduler queues |
| [**listClusters**](ClustersApi.md#listclusters) | **GET** /clusters | List clusters |
| [**rayProxyGet**](ClustersApi.md#rayproxyget) | **GET** /clusters/{id}/ray/{path} | Ray dashboard and job API (GET) |
| [**rayProxyPost**](ClustersApi.md#rayproxypost) | **POST** /clusters/{id}/ray/{path} | Ray dashboard and job API (POST) |
| [**resizeCluster**](ClustersApi.md#resizecluster) | **PATCH** /clusters/{id} | Resize a cluster |
| [**setClusterQueue**](ClustersApi.md#setclusterqueue) | **PUT** /clusters/{id}/queues/{name} | Create or update a scheduler queue |



## createCluster

> Cluster createCluster(clusterCreate)

Create a cluster

Creates a cluster of GPU machines joined on an encrypted private network (WireGuard) as one Kubernetes cluster, with Ray (KubeRay) and the KAI scheduler (NVIDIA\&#39;s open-source Run:ai scheduler) installed. GPU.ai rents &#x60;min_nodes&#x60; machines right away and adds machines when work waits for GPUs, up to &#x60;max_nodes&#x60;; a machine with no GPU work for &#x60;idle_timeout&#x60; seconds is removed, down to &#x60;min_nodes&#x60;. Each machine is billed like an instance. &#x60;placement&#x60; \&quot;spread\&quot; places machines on different suppliers where it can. Returns 422 &#x60;validation_failed&#x60; for a bad field, 409 &#x60;name_taken&#x60; for a duplicate name, 409 &#x60;limit_reached&#x60; at the per-organization cap, and 402 &#x60;insufficient_balance&#x60; when the prepaid balance is not positive (a cluster whose balance runs out later starts no machines until credit is added). Returns 409 &#x60;no_capacity&#x60;, with the nearest machine in stock as &#x60;alternative&#x60;, when no cluster supplier has the machine (in the requested regions) now; see GET /clusters/gpu-types. Also 409 &#x60;no_capacity&#x60; when the machine is in stock but every listing costs more than &#x60;max_price_per_hour&#x60;; the detail names the cheapest price. Clusters are for work that splits into independent pieces: batch inference, hyperparameter sweeps, evaluations and data processing. They are not for training one model across several machines, because the links between machines are slow. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { CreateClusterRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // ClusterCreate
    clusterCreate: ...,
  } satisfies CreateClusterRequest;

  try {
    const data = await api.createCluster(body);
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
| **clusterCreate** | [ClusterCreate](ClusterCreate.md) |  | |

### Return type

[**Cluster**](Cluster.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/problem+json`, `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **403** | &#x60;region_not_supported&#x60; — GPU.ai can\&#39;t provide this service in the caller\&#39;s country or region. Returned only for new spending (launches, deposits, key minting); reading, stopping and deleting resources are never refused, and support stays reachable.  |  -  |
| **201** | Created. |  * GPUAI-Warning -  <br>  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteCluster

> deleteCluster(id)

Delete a cluster

Deletes the cluster. Every machine is terminated within seconds and stops billing when terminated; the cost stays in your usage. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { DeleteClusterRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteClusterRequest;

  try {
    const data = await api.deleteCluster(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |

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
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteClusterQueue

> deleteClusterQueue(id, name)

Delete a scheduler queue

Deletes a queue. The default queue cannot be deleted. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { DeleteClusterQueueRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The queue\'s name (lowercase letters, digits and hyphens).
    name: name_example,
  } satisfies DeleteClusterQueueRequest;

  try {
    const data = await api.deleteClusterQueue(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **name** | `string` | The queue\&#39;s name (lowercase letters, digits and hyphens). | [Defaults to `undefined`] |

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


## getCluster

> Cluster getCluster(id)

Get a cluster

Returns one cluster with its machines, scheduler queues, the queued and running GPU work the head machine last reported, and the cost so far. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { GetClusterRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetClusterRequest;

  try {
    const data = await api.getCluster(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**Cluster**](Cluster.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The cluster. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getClusterGPUMetrics

> GPUMetrics getClusterGPUMetrics(id, range)

Read the GPU metrics of a cluster

Utilization, memory, power, and temperature of every GPU of the cluster\&#39;s machines, from NVIDIA DCGM Exporter (one reading every 15 seconds, kept in Prometheus for 150 days), at most 300 points per GPU. Machines are named by their Kubernetes node (node-0 is the head). &#x60;enabled&#x60; is false on a deployment without GPU Observability. Requires the &#x60;instances:read&#x60; scope. 

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { GetClusterGPUMetricsRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | How far back to look, 1m to 31d (default 1h). (optional)
    range: 1h,
  } satisfies GetClusterGPUMetricsRequest;

  try {
    const data = await api.getClusterGPUMetrics(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **range** | `string` | How far back to look, 1m to 31d (default 1h). | [Optional] [Defaults to `undefined`] |

### Return type

[**GPUMetrics**](GPUMetrics.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not found, or not owned by the caller\&#39;s organization. |  -  |
| **422** | The range is not valid. |  -  |
| **502** | Metrics could not be read right now. |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getClusterKubeconfig

> string getClusterKubeconfig(id)

Get a kubeconfig for a cluster

A kubeconfig whose server is the cluster\&#39;s Kubernetes API through GPU.ai and whose token is the API key of this request. Requires the &#x60;instances:read&#x60; scope; kubectl itself needs &#x60;instances:write&#x60;. The console\&#39;s download carries a short-lived credential instead (a &#x60;gpuai_kc_&#x60; token valid for 8 hours, for this cluster and the signed-in user only), which the Kubernetes route accepts in place of an API key. 404 for an unknown or deleted cluster.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { GetClusterKubeconfigRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetClusterKubeconfigRequest;

  try {
    const data = await api.getClusterKubeconfig(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |

### Return type

**string**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/yaml`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The kubeconfig. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getClusterTrial

> SoftwareTrial getClusterTrial()

Whether this organization\&#39;s first Ray clusters are free

Reports the Clusters free trial for this organization. When the deployment runs one, an organization\&#39;s first Ray clusters are free up to &#x60;cap_cents&#x60;. What their machines are billed is credited back to its balance as it is billed, until the credits reach the cap. One trial per organization, for organizations that had not used Clusters before the trial started. &#x60;enabled&#x60; is false when there is no trial. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { GetClusterTrialRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  try {
    const data = await api.getClusterTrial();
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


## kubernetesProxyGet

> kubernetesProxyGet(id, path)

Kubernetes API (GET)

Forwards to the cluster\&#39;s Kubernetes API with full rights in the cluster. Use it through kubectl with the kubeconfig from &#x60;/clusters/{id}/kubeconfig&#x60;. Every method is forwarded; GET and POST are listed. Exec and attach are not available. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { KubernetesProxyGetRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Any Kubernetes API path, such as api/v1/pods.
    path: path_example,
  } satisfies KubernetesProxyGetRequest;

  try {
    const data = await api.kubernetesProxyGet(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | Any Kubernetes API path, such as api/v1/pods. | [Defaults to `undefined`] |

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
| **200** | The Kubernetes API\&#39;s answer. |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## kubernetesProxyPost

> kubernetesProxyPost(id, path)

Kubernetes API (POST)

Forwards to the cluster\&#39;s Kubernetes API (see GET).

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { KubernetesProxyPostRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Any Kubernetes API path, such as api/v1/pods.
    path: path_example,
  } satisfies KubernetesProxyPostRequest;

  try {
    const data = await api.kubernetesProxyPost(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | Any Kubernetes API path, such as api/v1/pods. | [Defaults to `undefined`] |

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
| **200** | The Kubernetes API\&#39;s answer. |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listClusterGPUTypes

> GPUStockList listClusterGPUTypes()

List the machines clusters can start now

The GPU machines the cluster suppliers can start now, by GPU type and GPUs per machine (1, 2, 4 or 8), in stock first and cheapest first, with the regions that have stock. A create on a machine with nothing in stock is refused with 409 &#x60;no_capacity&#x60;, naming the nearest machine in stock in &#x60;alternative&#x60;. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { ListClusterGPUTypesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  try {
    const data = await api.listClusterGPUTypes();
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


## listClusterQueues

> ClusterQueueList listClusterQueues(id)

List a cluster\&#39;s scheduler queues

Lists the KAI scheduler queues with their priority, GPU quota and limit, and the GPUs each uses and has waiting. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { ListClusterQueuesRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ListClusterQueuesRequest;

  try {
    const data = await api.listClusterQueues(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |

### Return type

[**ClusterQueueList**](ClusterQueueList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The queues. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listClusters

> ClusterList listClusters()

List clusters

Lists the organization\&#39;s clusters (and deleted ones whose machines are still being released) with status, machine counts and cost so far. Requires the &#x60;instances:read&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { ListClustersRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  try {
    const data = await api.listClusters();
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

[**ClusterList**](ClusterList.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The organization\&#39;s clusters. |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rayProxyGet

> any rayProxyGet(id, path)

Ray dashboard and job API (GET)

Forwards to the cluster\&#39;s Ray dashboard. Use &#x60;https://api.gpu.ai/v1/clusters/{id}/ray&#x60; as the address of &#x60;ray job submit&#x60; with the API key in an Authorization header. Every method is forwarded; GET and POST are listed. In Ray\&#39;s job API, &#x60;api/jobs/&#x60; lists the jobs, &#x60;api/jobs/{submission_id}&#x60; reads one and &#x60;api/jobs/{submission_id}/logs&#x60; returns its log, which Ray collects from every machine. Returns 503 &#x60;cluster_not_ready&#x60; until the head machine is up. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { RayProxyGetRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Any Ray dashboard or job API path, such as api/jobs/.
    path: path_example,
  } satisfies RayProxyGetRequest;

  try {
    const data = await api.rayProxyGet(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | Any Ray dashboard or job API path, such as api/jobs/. | [Defaults to `undefined`] |

### Return type

**any**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Ray dashboard\&#39;s answer, JSON for the job API. |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## rayProxyPost

> any rayProxyPost(id, path, requestBody)

Ray dashboard and job API (POST)

Forwards to the cluster\&#39;s Ray dashboard (see GET). POST &#x60;api/jobs/&#x60; with a body such as &#x60;{\&quot;entrypoint\&quot;: \&quot;python batch.py\&quot;, \&quot;runtime_env\&quot;: {\&quot;pip\&quot;: [\&quot;vllm\&quot;]}}&#x60; submits a job and returns its &#x60;submission_id&#x60;; POST &#x60;api/jobs/{submission_id}/stop&#x60; stops it.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { RayProxyPostRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | Any Ray dashboard or job API path, such as api/jobs/.
    path: path_example,
    // { [key: string]: any | null; } (optional)
    requestBody: Object,
  } satisfies RayProxyPostRequest;

  try {
    const data = await api.rayProxyPost(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **path** | `string` | Any Ray dashboard or job API path, such as api/jobs/. | [Defaults to `undefined`] |
| **requestBody** | `{ [key: string]: any | null; }` |  | [Optional] |

### Return type

**any**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Ray dashboard\&#39;s answer, JSON for the job API. |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## resizeCluster

> Cluster resizeCluster(id, clusterResize)

Resize a cluster

Changes the minimum or maximum number of machines or the idle period. Machines are added within seconds when &#x60;min_nodes&#x60; rises; machines over a lowered &#x60;max_nodes&#x60; are drained and released. Returns 409 &#x60;cluster_deleting&#x60; for a cluster being deleted. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { ResizeClusterRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // ClusterResize
    clusterResize: ...,
  } satisfies ResizeClusterRequest;

  try {
    const data = await api.resizeCluster(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **clusterResize** | [ClusterResize](ClusterResize.md) |  | |

### Return type

[**Cluster**](Cluster.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The resized cluster. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setClusterQueue

> ClusterQueue setClusterQueue(id, name, clusterQueueSet)

Create or update a scheduler queue

Sets a queue. Pods choose it with the label &#x60;kai.scheduler/queue&#x60; and &#x60;schedulerName: kai-scheduler&#x60;. &#x60;gpu_quota&#x60; is the GPUs the queue is guaranteed and &#x60;gpu_limit&#x60; the most it may use (-1 for none); work over the limit waits until the queue\&#39;s own work frees GPUs, and adds no machines. Requires the &#x60;instances:write&#x60; scope.

### Example

```ts
import {
  Configuration,
  ClustersApi,
} from '@gpuai/sdk';
import type { SetClusterQueueRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new ClustersApi(config);

  const body = {
    // string | The cluster\'s id.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | The queue\'s name (lowercase letters, digits and hyphens).
    name: name_example,
    // ClusterQueueSet
    clusterQueueSet: ...,
  } satisfies SetClusterQueueRequest;

  try {
    const data = await api.setClusterQueue(body);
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
| **id** | `string` | The cluster\&#39;s id. | [Defaults to `undefined`] |
| **name** | `string` | The queue\&#39;s name (lowercase letters, digits and hyphens). | [Defaults to `undefined`] |
| **clusterQueueSet** | [ClusterQueueSet](ClusterQueueSet.md) |  | |

### Return type

[**ClusterQueue**](ClusterQueue.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The queue. |  -  |
| **404** | Error response (RFC 7807) |  -  |
| **0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

