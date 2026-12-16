

# PageDTO

Specify page size and the ID of the last fetched result.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**size** | **Integer** | Size of the page |  [optional] |
|**lastPageToken** | **String** | A reference to the last item in a page of results. Omit it to get the first page. To get the next page, copy &#x60;page.lastPageToken&#x60; from the previous response into &#x60;page.lastPageToken&#x60; of the next request, keeping the same filter and sort. |  [optional] |



