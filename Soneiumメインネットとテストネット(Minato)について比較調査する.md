Soneiumメインネットとテストネット(Minato)について比較調査します。
この調査のためのインスピレーションを与えてくれたs.k broに感謝します。

<img width="1108" height="515" alt="image" src="https://github.com/user-attachments/assets/107077af-c59f-4da0-977e-0f703fa017b6" />

## 使用できるメソッドの一覧

### Public Mainnet RPC Server

```
admin@Soneians:~$ curl -X POST https://rpc.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"error":{"code":-32601,"message":"Method not found"}}
```

### Public Minato RPC Server

```
admin@Soneians:~$ curl -X POST https://rpc.minato.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":{"eth":"1.0","net":"1.0","rpc":"1.0","txpool":"1.0","web3":"1.0"}}
```

### 独自構築したMinato nodeのRPCサーバ

```
admin@Soneians:~$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":{"debug":"1.0","eth":"1.0","net":"1.0","rpc":"1.0","txpool":"1.0","web3":"1.0"}}
```

### まとめ

 * Public Mainnet RPC Serverではメソッド一覧を取得することは許可されていない
 * Public Minato RPC Serverではdebug以外のメソッドが許可されている
 * 独自構築したMinato nodeのRPCサーバでは全てのメソッドの使用が許可されている


## イーサリアムチェーンIDの確認

### Public Mainnet RPC Server

```
admin@Soneians:~$ curl -s -X POST https://rpc.soneium.org/ \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x74c
admin@Soneians:~$ printf "%d\n" 0x74c
1868
```

### Public Minato RPC Server

 ```
 admin@Soneians:~$  curl -s -X POST https://rpc.minato.soneium.org/ \
 -H "Content-Type: application/json" \
 --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x79a
admin@Soneians:~$ printf "%d\n" 0x79a
1946
 ```

### まとめ

 * MainnetのチェーンIDは1868
 * MinatoのチェーンIDは1946

## OpenRPC Proxyサーバを起動してrpc_discoverメソッドを利用できるようにする



# 参考文献

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to claim Minato ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-claim-Minato-ETH-on-Soneium-Minato-(alchemy-faucet-method))
 * [How to deploy a contract to Sonieum Minato using Foundry](https://github.com/AstarPunks/Soneians/wiki/How-to-deploy-a-contract-to-Sonieum-Minato-using-Foundry)
 * https://docs.soneium.org/docs/builders/overview
 * https://ethereum.org/en/developers/docs/apis/json-rpc/
 * https://github.com/ethereum/execution-apis
 * https://docs.optimism.io/operators/node-operators/json-rpc


