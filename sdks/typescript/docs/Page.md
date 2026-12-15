# Page

Specify page size and the ID of the last fetched result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**size** | **number** | Size of the page | [optional] [default to 20]
**lastPageToken** | **string** | A reference to the last item in a page of results. Omit it to get the first page. To get the next page, copy &#x60;page.lastPageToken&#x60; from the previous response into &#x60;page.lastPageToken&#x60; of the next request, keeping the same filter and sort. | [optional] [default to undefined]

## Example

```typescript
import { Page } from '@ripple/payments-direct-client';

const instance: Page = {
    size,
    lastPageToken,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
