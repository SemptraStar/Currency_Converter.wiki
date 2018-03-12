Root path: `/api/currency/`

## Assets
Get all cached assets. This list is updated daily.

**URL**: `/api/currency/assets`

**Return data**

### [Asset](Data/#Asset)

| Parameter    | Type    | Description                                     |
| ------------ | ------- | -------------                                   |
| assetId      | string  | The internal asset id                           |
| name         | string  | Name of the asset                               |
| isTypeCrypto | bool    | Indicates whether the currency is crypto or not |

```json
[
     { "assetId" : "BTC", "name" : "Bitcoin", "isTypeCrypto" : true },
     { "assetId" : "BTCA", "name" : "Bitair", "isTypeCrypto" : true },
     { "assetId" : "UAH", "name" : "Ukrainian Hryvnia", "isTypeCrypto" : false }
]
```

***

## Exchange rates
Get exchange rate for assets.

**URL**: `/api/currency/exchangerates/[baseAssetId]/[quoteAssetId]/{assetsType}`

`assetsType` param is used to explicitly specify asset type.
There are might be assets with the same Id, but different types.
By default API returns first found assets, but you can specify the types by yourself.

| assetsType                     | Description                |
| ------------------------------ | -------------------------- |
| `crypto-to-crypto`             | both assets are crypto     |
| `crypto-to-quote`              | first asset is crypto      |
| `base-to-crypto`               | second asset is crypto     |
| `base-to-quote` (or any other) | both assets are not crypto | 

**Examples**

* `/api/currency/exchangerates/BTC/USD` - without `assetType`
* `/api/currency/exchangerates/ETH/BTC/crypto-to-crypto` - with`assetType`

**Return data**

### [ExchangeRate](Data/#ExchangeRate)

| Parameter  | Type     | Description                                                 |
| ---------- | -------- | ----------------------------------------------------------- |
| assetBase  | [Asset](Data/#Asset) | The asset of which is transferred               |
| assetQuote | [Asset](Data/#Asset) | The asset in which to transfer                  |
| rate       | decimal              | Value of current conversion                     |
| time       | DateTime             | Time when this rate has been received           |

```json
{
    "assetBase":
    {
            "assetId" : "BTC",
            "name" : "Bitcoin",
            "isTypeCrypto" : true
    },
    "assetQuote":
    {
            "assetId" : "USD",
            "name" : "United States dollar",
            "isTypeCrypto" : false
    },
    "rate" : 9867.19,
    "time" : "2018-03-12T12:15:04.4639073+02:00"
}
```