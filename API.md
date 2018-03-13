Root path: `/api/currency/`

## Assets
Get all cached assets. This list is updated daily.

**URL**: `/api/currency/assets`

**Return data**

### [Asset](Data/#Asset)

| Parameter | Type                 | Description                                   |
| --------- | -------------------- | --------------------------------------------- |
| message   | string               | Result message. Success if asset is returned. |
| asset     | [Asset](Data/#Asset) | Asset object                                  |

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

| Parameter  | Type                 | Description                                                  |
| ---------- | -------------------- | ------------------------------------------------------------ |
| message      | string                             | Result message. Success if rate is returned. |
| exchangeRate | [ExchangeRate](Data/#ExchangeRate) | Exchange rate object.                        |

```json
{
    "message": "Success",
    "exchangeRate": {
        "assetBase": {
            "assetId": "BTC",
            "name": "Bitcoin",
            "isTypeCrypto": true
        },
        "assetQuote": {
            "assetId": "USD",
            "name": "United States dollar",
            "isTypeCrypto": false
        },
        "rate": 9203.15,
        "time": "2018-03-13T10:02:53.196779+02:00"
    }
}
```