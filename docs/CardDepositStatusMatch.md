
# CardDepositStatusMatch

The deposit-match promotion\'s decision, once credited (absent when no promotion applied).

## Properties

Name | Type
------------ | -------------
`status` | string
`matchCents` | number
`reason` | string
`holdUntil` | Date

## Example

```typescript
import type { CardDepositStatusMatch } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "status": null,
  "matchCents": null,
  "reason": null,
  "holdUntil": null,
} satisfies CardDepositStatusMatch

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CardDepositStatusMatch
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


