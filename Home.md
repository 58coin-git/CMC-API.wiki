官网地址： https://www.58ex.com



# OVERVIEW
1. Summary: Overview of market data for all tickers<br>
2. ASSETS: In depth details on crypto currencies available on the exchange.<br>
3. TICKER: 24-hour rolling window price change statistics for all markets.<br>
4. ORDERBOOK: Market depth of a trading pair. One array containing a list of ask prices and another array containing bid prices. Query for level 2 order book with full depth available as minimum requirement.<br>
5. TRADES: Recently completed trades for a given market. 24 hour historical full trades available as minimum requirement.<br>



# API
baseurl: https://openapi.58ex.com

### Summary
```
GET /v1/spot/cmc/summary
```
Parameters: NONE<br>
Response: <br>
```
{
    "code":0,
    "data":{
        "LTC_BTC":{
            "percentChange":"1.75",
            "high24hr":"0.006762",
            "last":"0.006743",
            "highestBid":"0.006762",
            "id":1,
            "quoteVolume":"8588.47676797",
            "baseVolume":"1273687.79",
            "lowestAsk":"0.006571",
            "low24hr":"0.006571"
        },
        "EOS_BTC":{
            "percentChange":"1.6",
            "high24hr":"0.000385",
            "last":"0.000381",
            "highestBid":"0.000385",
            "id":37,
            "quoteVolume":"12955.99090026",
            "baseVolume":"34005225.46",
            "lowestAsk":"0.000373",
            "low24hr":"0.000373"
        }
    },
    "message":null
}
```

<br>

### ASSETS
```
GET /v1/spot/cmc/assets
```
The assets endpoint is to provide a detailed summary for each currency available on the exchange.<br>
**Parameters**: NONE<br>
**Response**: <br>
```
{
    "code":0,
    "data":{
        "BTC":{
            "max_withdraw":"10000000000",
            "maker_fee":"0",
            "name":"Bitcoin",
            "taker_fee":"0",
            "can_withdraw":"true",
            "can_deposit":"true",
            "unified_cryptoasset_id":"1",
            "min_withdraw":"0.01000000"
        },
        "ETC":{
            "max_withdraw":"10000000000",
            "maker_fee":"0",
            "name":"Ethereum Classic",
            "taker_fee":"0",
            "can_withdraw":"true",
            "can_deposit":"true",
            "unified_cryptoasset_id":"1321",
            "min_withdraw":"0.50000000"
        },
        "XRP":{
            "max_withdraw":"10000000000",
            "maker_fee":"0",
            "name":"ripple",
            "taker_fee":"0",
            "can_withdraw":"true",
            "can_deposit":"true",
            "unified_cryptoasset_id":"52",
            "min_withdraw":"100.00000000"
        }
    },
    "message":null
}
```

<br>
Assets response descriptions.

 | Name | Type | Status | Description |
 | --- | --- | --- | --- |
 | name | string | Recommended | Name of cryptocurrency. |
 | unified_cryptoasset_id | integer | Recommended | Unique ID of cryptocurrency assigned by Unified Cryptoasset ID. |
 | can_withdraw | boolean | Recommended | Identifies whether withdraws are enabled or disabled. |
 | can_deposit | boolean | Recommended | Identifies whether deposits are enabled or disabled. |
 | min_withdraw | string | Recommended | Identifies the single minimum withdraw amount of a cryptocurrency. |
 | max_withdraw | string | Recommended | Identifies the single maximum withdraw amount of a cryptocurrency. |
 | maker_fee | string | Recommended | Fees applied when liquidity is added to the order book. |
 | taker_fee | string | Recommended | Fees applied when liquidity is removed from the order book. |

<br>

### TICKER 
```
GET /v1/spot/cmc/ticker
```
The ticker endpoint is to provide a 24-hour pricing and volume summary for each market pair available on the exchange.<br>
**Parameters**: NONE<br>
**Response**: <br>
```
{
    "code":0,
    "data":{
        "LTC_BTC":{
            "base_id":"2",
            "quote_volume":"8701.67095936",
            "quote_id":"1",
            "base_volume":"1291815.76",
            "last_price":"0.006736"
        },
        "EOS_BTC":{
            "base_id":"1765",
            "quote_volume":"13088.83764879",
            "quote_id":"1",
            "base_volume":"34353904.59",
            "last_price":"0.000381"
        }
    },
    "message":null
}
```
<br>
Ticker response descriptions.

 | Name | Type | Status | Description |
 | --- | --- | --- | --- |
 | base_id | integer | Recommended | The quote pair Unified Cryptoasset ID. |
 | quote_id | integer | Recommended | he base pair Unified Cryptoasset ID. |
 | last_price | string | Mandatory | The price of the last executed order |
 | base_volume | string | Mandatory | 24 hour trading volume in base pair volume |
 | quote_volume | string | Mandatory | 24 hour trading volume in quote pair volume |
<br>


### ORDERBOOK
```
GET /v1/spot/cmc/orderbook?market_pair=ltc_usdt
```
The order book endpoint is to provide a complete level 2 order book (arranged by best asks/bids) with full depth returned for a given market pair.<br>
**Parameters**: 
<br>

 | Name | Type | Status | Description |
 | --- | --- | --- | --- |
 | market_pair | string | Mandatory | A pair such as "LTC_BTC" |



**Response**: <br>
```
{
    "code":0,
    "data":{
        "asks":[
            [
                "62.05",
                "111.132"
            ],
            [
                "62.06",
                "202.86"
            ],
            [
                "62.07",
                "803.208"
            ],
            [
                "62.08",
                "882"
            ],
            [
                "62.1",
                "882"
            ]
        ],
        "bids":[
            [
                "61.98",
                "936"
            ],
            [
                "61.99",
                "1211.76"
            ],
            [
                "62.01",
                "918"
            ],
            [
                "62.02",
                "244.8"
            ],
            [
                "62.03",
                "115.668"
            ]
        ]
    },
    "message":null
}
```
<br>
Order book response descriptions.

 | Name | Type | Status | Description |
 | --- | --- | --- | --- |
 | timestamp | timestamp | Mandatory | Unix timestamp in milliseconds for when the last updated time occurred. |
 | bids | array | Mandatory | An array containing 2 elements. The offer price and quantity for each bid order. |
 | asks | array | Mandatory | An array containing 2 elements. The ask price and quantity for each ask order. |
<br>

### TRADES 
```
GET /v1/spot/cmc/trades?market_pair=btc_usdt&type=buy
```
The trades endpoint is to return data on all recently completed trades for a given market pair.<br>
**Parameters**: 

 | Name | Type | Status | Description |
 | --- | --- | --- | --- |
 | market_pair | string | Mandatory | A pair such as "LTC_BTC" |
 | type | string | Recommended | Query buy side or sell side only. |


**Response**: <br>
```
{
    "code":0,
    "data":[
        {
            "trade_timestamp":"1573192338000",
            "price":"9211.32",
            "quote_volume":"1326.43008",
            "base_volume":"0.144",
            "type":"sell",
            "tradeID":453661968
        },
        {
            "trade_timestamp":"1573192335000",
            "price":"9211.82",
            "quote_volume":"1308.07844",
            "base_volume":"0.142",
            "type":"sell",
            "tradeID":453661965
        },
        {
            "trade_timestamp":"1573192333000",
            "price":"9211.87",
            "quote_volume":"838.28017",
            "base_volume":"0.091",
            "type":"buy",
            "tradeID":453661962
        }
    ],
    "message":null
}
```
Trades response descriptions.

 | Name | Type | Status | Description |
 | --- | --- | --- | --- |
 | trade_id | long | Mandatory | A unique ID associated with the trade for the currency pair transaction |
 | price | string | Mandatory | Transaction price in base pair volume. |
 | base_volume | string | Mandatory | Transaction amount in base pair volume. |
 | quote_volume | string | Mandatory | Transaction amount in quote pair volume. |
 | trade_timestamp | timestamp | Mandatory | Unix timestamp in milliseconds for when the transaction occurred. |
 | type | string | Mandatory | Used to determine whether or not the transaction originated as a buy or sell. <br>buy – Identifies an ask was removed from the order book. <br>sell – Identifies a bid was removed from the order book.|



