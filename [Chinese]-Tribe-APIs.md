# Enabling the Tribe APIs

启动 Spectrum 后可以在 console 中直接使用 `tribe` 相关 api ，如果要在 rpc 接口中使用则需要手动开启

方法如下：

```bash
#> smc --wsapi tribe,[other api] --ws --rpcapi tribe,[other api] --rpc 
```

## Tribe APIs


### tribe_bind

将给定的的账户 Addr 与当前节点的 minerAddress 进行绑定，目的是当节点被选为出块节点时，可以将出块奖励到 Addr ，以方便管理收益，此操作支持一个 Addr 对应多个节点的绑定关系，即多个矿工节点可以汇总收益到同一个 Addr

这个 API 不建议在远程 RPC 中使用，因为此处输入参数中的 Account 必须在当前节点的 Keystore 中, 适合在本地 RPC 中使用，例如 PC 钱包或者 Meshbox 的 Webconsole 等.

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.bind(account,passphrase)|
|RPC	|{"method": "tribe_bind", "params": [account,passphrase]}|

#### Example

```bash
>tribe.bind("0x84904c6609D91cE087Bd7C82db26Bdc4DCd8b629","password")
0xe7b2e4d5af0304d71219d5ec30e34342bbb1a74acedd3056643fdb4b46bf45ea
```


### tribe_bindInfo

根据给定的 account 地址来查询绑定关系，并可以指定区块号查询，参数可以传空，此时按照 minerAddress 来进行查询

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.bindInfo(account,num)|
|RPC	|{"method": "tribe_bindInfo", "params": [account,num]}|

#### Example
```bash
> tribe.bindInfo("0x2b72f0a72db42b399f9b99ba02f6f4541689adfc",eth.blockNumber)
{
  from: "0x84904c6609d91ce087bd7c82db26bdc4dcd8b629",
  nodeids: ["0x2d99b208729e5a9f9a3b83d4f4c7918ad89f7102", "0x2b72f0a72db42b399f9b99ba02f6f4541689adfc"]
}
```


### tribe_bindSign

钱包和 App 可以通过局域网访问 RPC 获得签名信息，并且作为 “绑定/解绑” 合约的输入参数，完成脱离 Keystore 的 “绑定/解绑” 操作

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.bindSign(account)|
|RPC	|{"method": "tribe_bindSign", "params": [account]}|

#### Example

```bash
> tribe.bindSign("0x84904c6609d91ce087bd7c82db26bdc4dcd8b629")
"cb06c61f6e82f79b7abb0035bfa2483ab49599c348a3d741c385f7dc075b263c0957fc752385857ec66f37621d153e624c7e07a229b71a34e5133f14fd131a1401"
```

### tribe_unbind

将给定的的账户 Addr 与当前节点的 minerAddress 解除绑定

这个 API 不建议在远程 RPC 中使用，因为此处输入参数中的 Account 必须在当前节点的 Keystore 中, 适合在本地 RPC 中使用，例如 PC 钱包或者 Meshbox 的 Webconsole 等.

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.unbind(account,passphrase)|
|RPC	|{"method": "tribe_unbind", "params": [account,passphrase]}|

#### Example

```bash
>tribe.unbind("0x84904c6609D91cE087Bd7C82db26Bdc4DCd8b629","password")
0xe7b2e4d5af0304d71219d5ec30e34342bbb1a74acedd3056643fdb4b46bf45ea
```

### tribe_pocDeposit

可以通过局域网访问 RPC 完成POC抵押

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.pocDeposit(account,passphrase)|
|RPC	|{"method": "tribe_pocDeposit", "params": [account,passphrase]}|

#### Example

```bash
>tribe.pocDeposit("0x84904c6609D91cE087Bd7C82db26Bdc4DCd8b629","password")
0xe7b2e4d5af0304d71219d5ec30e34342bbb1a74acedd3056643fdb4b46bf45ea

### tribe_pocStart

可以通过局域网访问 RPC 恢复节点的挖矿功能

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.pocStart(account,passphrase)|
|RPC	|{"method": "tribe_pocStart", "params": [account,passphrase]}|

#### Example

```bash
>tribe.pocStart("0x84904c6609D91cE087Bd7C82db26Bdc4DCd8b629","password")
0xe7b2e4d5af0304d71219d5ec30e34342bbb1a74acedd3056643fdb4b46bf45ea

### tribe_pocStop

可以通过局域网访问 RPC 暂停节点的挖矿功能

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.pocStop(account,passphrase)|
|RPC	|{"method": "tribe_pocStop", "params": [account,passphrase]}|

#### Example

```bash
>tribe.pocStop("0x84904c6609D91cE087Bd7C82db26Bdc4DCd8b629","password")
0xe7b2e4d5af0304d71219d5ec30e34342bbb1a74acedd3056643fdb4b46bf45ea

### tribe_pocWithdraw

可以通过局域网访问 RPC 暂停节点的挖矿功能

|Client|	Method invocation|
|:-:|:-|
|Console|tribe.pocWithdraw(account,passphrase)|
|RPC	|{"method": "tribe_pocWithdraw", "params": [account,passphrase]}|

#### Example

```bash
>tribe.pocWithdraw("0x84904c6609D91cE087Bd7C82db26Bdc4DCd8b629","password")
0xe7b2e4d5af0304d71219d5ec30e34342bbb1a74acedd3056643fdb4b46bf45ea


### tribe_getMiner
TODO

### tribe_getSigners
TODO

### tribe_getStatus
TODO

### tribe_history
TODO



