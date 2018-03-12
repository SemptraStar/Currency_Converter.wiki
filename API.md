Root path: `/api/currency/`

## Assets
Get all cached assets. This list is updated daily.

**URL**: `/api/currency/assets`

**Return data**

### [Asset](Data/#Asset)

| Parameter | Type | Description  |
| ------------- | ------------- | ------------- |
| assetId | string  | The internal asset id |
| name | string  | Name of the asset |
| isTypeCrypto | bool | Indicates whether the currency is crypto or not |
