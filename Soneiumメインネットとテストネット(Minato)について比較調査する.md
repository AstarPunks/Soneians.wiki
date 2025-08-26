Soneiumメインネットとテストネット(Minato)について比較調査しようとしています。

## イーサリアムチェーンIDの確認

 * MainNet

```
admin@Soneians:~$ curl -s -X POST https://rpc.soneium.org/ \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x74c
admin@Soneians:~$ printf "%d\n" 0x74c
1868
```

 * Minato

 ```
 admin@Soneians:~$  curl -s -X POST https://rpc.minato.soneium.org/ \
 -H "Content-Type: application/json" \
 --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x79a
admin@Soneians:~$ printf "%d\n" 0x79a
1946
 ```


# 参考文献

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to claim Minato ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-claim-Minato-ETH-on-Soneium-Minato-(alchemy-faucet-method))
 * [How to deploy a contract to Sonieum Minato using Foundry](https://github.com/AstarPunks/Soneians/wiki/How-to-deploy-a-contract-to-Sonieum-Minato-using-Foundry)
 * https://docs.soneium.org/docs/builders/overview


