Rackle's tipping system API:

GET /getaddress?from=<uid>&to=<uid> - Provides an omnicoin address. This address will be tied to the from and to UIDs so we can track which user the transaction comes from.<br />
GET /getaddress?to=1439038&from=1439038 <br />
{"address":"oHgnLf3kk4dNNyDgWKfTUPgsxcDBBYvvAL"}

GET /gettips?uid=<uid> - Returns a list of all tips sent to the user. <br />
Request - GET /listtips?uid=1439038 <br />
[{"from":"1439038","amount":"105000000","txhash":"F6B4107FA41B46F3FFF14B73495FEF568CE6BC65F3E0920E95711EE5440305C6","time":"2015-01-26 20:04:31"}]