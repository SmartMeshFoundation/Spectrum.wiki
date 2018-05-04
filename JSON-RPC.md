# JSON RPC API
It is fully compatible with [Ethereum JSON RPC](https://github.com/ethereum/wiki/wiki/JSON-RPC) interface. This document only lists additional interfaces.

# JSON-RPC Endpoint

Default JSON-RPC endpoints:  

* localhost:18545
 
You can start the HTTP JSON-RPC with the --rpc flag
If accessing the RPC from a browser, CORS will need to be enabled with the appropriate domain set. Otherwise, JavaScript calls are limit by the same-origin policy and requests will fail:

`
geth --rpc --rpccorsdomain "http://localhost:3000"
`

The JSON RPC can also be started from the geth console using the admin.startRPC(addr, port) command.

dog | bird | cat
----|------|----
foo | foo  | foo
bar | bar  | bar
baz | baz  | baz
