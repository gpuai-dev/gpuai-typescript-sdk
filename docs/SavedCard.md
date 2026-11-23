
# SavedCard

A saved card. Brand, last 4 digits and expiry only; never a card number.

## Properties

Name | Type
------------ | -------------
`id` | string
`brand` | string
`last4` | string
`expMonth` | number
`expYear` | number
`isDefault` | boolean

## Example

```typescript
import type { SavedCard } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": pm_1Pxyz,
  "brand": visa,
  "last4": 4242,
  "expMonth": null,
  "expYear": null,
  "isDefault": null,
} satisfies SavedCard

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SavedCard
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


