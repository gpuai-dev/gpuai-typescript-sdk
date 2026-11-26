
# Cluster


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`gpuType` | string
`gpusPerNode` | number
`minNodes` | number
`maxNodes` | number
`regions` | Array&lt;string&gt;
`placement` | string
`idleTimeout` | number
`status` | string
`nodes` | [ClusterNodeCounts](ClusterNodeCounts.md)
`maxPricePerHour` | number
`pricePerHour` | number
`cost` | number
`demandGpus` | number
`rayAddress` | string
`kubernetesUrl` | string
`lastError` | string
`createdAt` | Date
`deletedAt` | Date
`machines` | [Array&lt;ClusterMachine&gt;](ClusterMachine.md)
`queues` | [Array&lt;ClusterQueue&gt;](ClusterQueue.md)
`workloads` | [Array&lt;ClusterWorkload&gt;](ClusterWorkload.md)
`kubernetesNodes` | [Array&lt;ClusterK8sNode&gt;](ClusterK8sNode.md)
`report` | [ClusterReport](ClusterReport.md)

## Example

```typescript
import type { Cluster } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "gpuType": null,
  "gpusPerNode": null,
  "minNodes": null,
  "maxNodes": null,
  "regions": null,
  "placement": null,
  "idleTimeout": null,
  "status": null,
  "nodes": null,
  "maxPricePerHour": null,
  "pricePerHour": null,
  "cost": null,
  "demandGpus": null,
  "rayAddress": https://api.gpu.ai/v1/clusters/3f1c2a7e-0000-4000-8000-000000000000/ray,
  "kubernetesUrl": null,
  "lastError": null,
  "createdAt": null,
  "deletedAt": null,
  "machines": null,
  "queues": null,
  "workloads": null,
  "kubernetesNodes": null,
  "report": null,
} satisfies Cluster

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Cluster
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


