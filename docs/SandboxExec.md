
# SandboxExec


## Properties

Name | Type
------------ | -------------
`id` | string
`sandboxId` | string
`kind` | string
`command` | Array&lt;string&gt;
`status` | string
`exitCode` | number
`error` | string
`stdout` | string
`stderr` | string
`outputComplete` | boolean
`outputTruncated` | boolean
`outputBytes` | number
`timeout` | number
`createdAt` | Date
`startedAt` | Date
`finishedAt` | Date

## Example

```typescript
import type { SandboxExec } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "sandboxId": null,
  "kind": null,
  "command": null,
  "status": null,
  "exitCode": null,
  "error": null,
  "stdout": null,
  "stderr": null,
  "outputComplete": null,
  "outputTruncated": null,
  "outputBytes": null,
  "timeout": null,
  "createdAt": null,
  "startedAt": null,
  "finishedAt": null,
} satisfies SandboxExec

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxExec
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


