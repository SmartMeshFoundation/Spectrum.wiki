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

Get a list of signers in the specified block

**Parameters**
1. block hash , Default last block bash

<pre><code>params:["0xaecea29d1411b6a3788f0772e1df52f837a4f754fb3ef152f860e8a2aaf88219"]</code></pre>

**Returns**
List of signers 

**Example**
<pre><code>//Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tribe_getSigners","params":["0xaecea29d1411b6a3788f0772e1df52f837a4f754fb3ef152f860e8a2aaf88219"],"id":1}'

//Response
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "address": "0x3a5fbac6ca913599c5fde8c1638db58d01de8a48",
      "score": 3
    },
    {
      "address": "0xad4c80164065a3c33dd2014908c7563eff88ab49",
      "score": 3
    },
    {
      "address": "0xc22d53456abd14da347517a4b47ea24866b8e3ae",
      "score": 3
    }
  ]
}
</code></pre>

## <a name='tribe_getStatus'>tribe_getStatus</a>

Get consensus status in the specified block

**Parameters**
1. block hash , Default last block bash

<pre><code>params:["0xaecea29d1411b6a3788f0772e1df52f837a4f754fb3ef152f860e8a2aaf88219"]</code></pre>

**Returns**
Consensus status

**Example**
<pre><code>//Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tribe_getStatus","params":["0xaecea29d1411b6a3788f0772e1df52f837a4f754fb3ef152f860e8a2aaf88219"],"id":1}'

//Response
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "signers": [
      {
        "address": "0x3a5fbac6ca913599c5fde8c1638db58d01de8a48",
        "score": 3
      },
      {
        "address": "0xad4c80164065a3c33dd2014908c7563eff88ab49",
        "score": 3
      },
      {
        "address": "0xc22d53456abd14da347517a4b47ea24866b8e3ae",
        "score": 3
      }
    ],
    "volunteers": [],
    "signerLevel": "None",
    "number": 3,
    "totalSinner": 0,
    "epoch": 5760,
    "signerLimit": 17,
    "volunteerLimit": 70
  }
}
</code></pre>


## <a name='tribe_getSinners'>tribe_getSinners</a>
## <a name='tribe_getHistory'>tribe_getHistory</a>
## <a name='tribe_getMiner'>tribe_getMiner</a>




