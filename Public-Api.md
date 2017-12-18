# getmarkets
Used to get the open and available trading markets at Bittrex along with other metadata.

### Parameters
None

### PHP Snipet
```
$obj = new Bittrex();
$results = $obj->getmarkets();
```
The above snippet will call the getmarkets function and put the returned data as an array into `$results`. View the response example below to see the returned data sets. 

### Response Example
```
Response
{
	"success" : true,
	"message" : "",
	"result" : [{
			"MarketCurrency" : "LTC",
			"BaseCurrency" : "BTC",
			"MarketCurrencyLong" : "Litecoin",
			"BaseCurrencyLong" : "Bitcoin",
			"MinTradeSize" : 0.01000000,
			"MarketName" : "BTC-LTC",
			"IsActive" : true,
			"Created" : "2014-02-13T00:00:00"
		}, {
			"MarketCurrency" : "DOGE",
			"BaseCurrency" : "BTC",
			"MarketCurrencyLong" : "Dogecoin",
			"BaseCurrencyLong" : "Bitcoin",
			"MinTradeSize" : 100.00000000,
			"MarketName" : "BTC-DOGE",
			"IsActive" : true,
			"Created" : "2014-02-13T00:00:00"
		}
    ]
}
```
### Using The Data
The following snippets are in reference to the example results:

`$results[sucess]` would return `true`

`$results[result][0][MinTradeSize]` would return `0.01000000`

***
# getcurrencies
Used to get all supported currencies at Bittrex along with other metadata.

### Parameters
None

### PHP Snipet
```
$obj = new Bittrex();
$results = $obj->getcurrencies();
```
The above snippet will call the getcurrencies function and put the returned data as an array into `$results`. View the response example below to see the returned data sets. 

### Response Example
```
{
	"success" : true,
	"message" : "",
	"result" : [{
			"Currency" : "BTC",
			"CurrencyLong" : "Bitcoin",
			"MinConfirmation" : 2,
			"TxFee" : 0.00020000,
			"IsActive" : true,
			"CoinType" : "BITCOIN",
			"BaseAddress" : null
		}, {
			"Currency" : "LTC",
			"CurrencyLong" : "Litecoin",
			"MinConfirmation" : 5,
			"TxFee" : 0.00200000,
			"IsActive" : true,
			"CoinType" : "BITCOIN",
			"BaseAddress" : null
		}
    ]
}
```
### Using The Data
The following snippets are in reference to the example results:

`$results[result][0][IsActive]` would return `true`

`$results[result][1][MinConfirmation]` would return `5`

***
