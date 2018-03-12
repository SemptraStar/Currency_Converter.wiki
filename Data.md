# Data types
This page contains the description of all data types used in API section.

## Asset

| Parameter    | Type    | Description                                     |
| ------------ | ------- | ----------------------------------------------- |
| assetId      | string  | The internal asset id                           |
| name         | string  | Name of the asset                               |
| isTypeCrypto | bool    | Indicates whether the currency is crypto or not |

## ExchangeRate

| Parameter  | Type     | Description                                           |
| ---------- | -------- | ----------------------------------------------------- |
| assetBase  | [Asset](Data/#Asset) | The asset of which is transferred               |
| assetQuote | [Asset](Data/#Asset) | The asset in which to transfer                  |
| rate       | decimal        | Value of current conversion                     |
| time       | DateTime       | Time when this rate has been received           |