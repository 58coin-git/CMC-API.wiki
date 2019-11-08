官网地址： https://www.58ex.com



# OVERVIEW
1. Summary: Overview of market data for all tickers<br>
2. ASSETS: In depth details on crypto currencies available on the exchange.<br>
3. TICKER: 24-hour rolling window price change statistics for all markets.<br>
4. ORDERBOOK: Market depth of a trading pair. One array containing a list of ask prices and another array containing bid prices. Query for level 2 order book with full depth available as minimum requirement.<br>
5. TRADES: Recently completed trades for a given market. 24 hour historical full trades available as minimum requirement.<br>



# API
baseurl: https://openapi.58ex.com

1. Summary: GET /v1/spot/cmc/summary
`{`
    `"code":0,`
    `"data":{`
        `"LTC_BTC":{`
            `"percentChange":"1.75",`
            `"high24hr":"0.006762",`
            `"last":"0.006743",`
            `"highestBid":"0.006762",`
            `"id":1,`
            `"quoteVolume":"8588.47676797",`
            `"baseVolume":"1273687.79",`
            `"lowestAsk":"0.006571",`
            `"low24hr":"0.006571"`
        `},`
        `"EOS_BTC":{`
            `"percentChange":"1.6",`
            `"high24hr":"0.000385",`
            `"last":"0.000381",`
            `"highestBid":"0.000385",`
            `"id":37,`
            `"quoteVolume":"12955.99090026",`
            `"baseVolume":"34005225.46",`
            `"lowestAsk":"0.000373",`
            `"low24hr":"0.000373"`
        `}`
    `}`
`}`


2. ASSETS: GET /v1/spot/cmc/assets



3. TICKER: /v1/spot/cmc/ticker


4. ORDERBOOK: /v1/spot/cmc/orderbook



5. TRADES: /v1/spot/cmc/trades


