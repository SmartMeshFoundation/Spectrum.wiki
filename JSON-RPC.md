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

# Additional methods 
- [tribe_getSigners](#tribe_getSigners)
- [tribe_getStatus](#tribe_getStatus)
- [tribe_getSinners](#tribe_getSinners)
- [tribe_getHistory](#tribe_getHistory)
- [tribe_getMiner](#tribe_getMiner)


# API Reference
## <a name='tribe_getSigners'>tribe_getSigners</a>  
## <a name='tribe_getStatus'>tribe_getStatus</a>
## <a name='tribe_getSinners'>tribe_getSinners</a>
## <a name='tribe_getHistory'>tribe_getHistory</a>
## <a name='tribe_getMiner'>tribe_getMiner</a>




