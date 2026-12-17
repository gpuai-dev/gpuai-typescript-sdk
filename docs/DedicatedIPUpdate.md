
# DedicatedIPUpdate

Changes to an instance\'s dedicated IP. Only the PROXY protocol choice can change after launch; the address and the forwarded ports cannot.

## Properties

Name | Type
------------ | -------------
`proxyProtocolPorts` | Array&lt;number&gt;

## Example

```typescript
import type { DedicatedIPUpdate } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "proxyProtocolPorts": [443],
} satisfies DedicatedIPUpdate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DedicatedIPUpdate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


