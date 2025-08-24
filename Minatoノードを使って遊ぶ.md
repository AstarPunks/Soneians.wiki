## 事前準備

このwikiを見る前に以下のwikiをご覧ください。以下のwikiの手順を終えているなら、あなたは完全同期済みのMinato nodeとMinato Ethを持っています。

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to prepare test ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-prepare-test-ETH-on-Soneium-Minato-(alchemy-faucet-method))

## 事前確認

### ノード同期状態を確認する

 * resultにfalseが返ってくる場合は同期処理は完了している

```
admin@Soneians:~/soneium-minato-node$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":false}
```

### ウォレットにMinato ETHがあるかを確認する

 * ウォレットに0.1ETHを保有していることを自己RPCから確認できた

```
admin@Soneians:~/soneium-minato-node$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x53869B88306EB505f0fC66DaE482D42033F85253","latest"],"id":1}'
{"jsonrpc":"2.0","id":1,"result":"0x16345785d8a0000"}
admin@Soneians:~/soneium-minato-node$ python3 -c 'print(int("0x16345785d8a0000",16)/1e18)'
0.1
```

### Minatoノード番号を確認する

```
admin@Soneians:~/foundry$ curl -s -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x79a
admin@Soneians:~/foundry$ printf "%d\n" 0x79a
1946
```

## Foundryを使って遊ぶ

### Foundryのインストール

```
admin@Soneians:~/foundry$ curl -L https://foundry.paradigm.xyz | bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   167  100   167    0     0   1588      0 --:--:-- --:--:-- --:--:--  1575
100  2196  100  2196    0     0   6489      0 --:--:-- --:--:-- --:--:--  6489
Installing foundryup...

Detected your preferred shell is bash and added foundryup to PATH.
Run 'source /home/admin/.bashrc' or start a new terminal session to use foundryup.
Then, simply run 'foundryup' to install Foundry.
admin@Soneians:~/foundry$ exec $SHELL -l
admin@Soneians:~/foundry$ foundryup


.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx

 ╔═╗ ╔═╗ ╦ ╦ ╔╗╔ ╔╦╗ ╦═╗ ╦ ╦         Portable and modular toolkit
 ╠╣  ║ ║ ║ ║ ║║║  ║║ ╠╦╝ ╚╦╝    for Ethereum Application Development
 ╚   ╚═╝ ╚═╝ ╝╚╝ ═╩╝ ╩╚═  ╩                 written in Rust.

.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx

Repo       : https://github.com/foundry-rs/foundry
Book       : https://book.getfoundry.sh/
Chat       : https://t.me/foundry_rs/
Support    : https://t.me/foundry_support/
Contribute : https://github.com/foundry-rs/foundry/blob/master/CONTRIBUTING.md

.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx.xOx
```

# 参考文献

 * https://docs.soneium.org/docs/learn/tutorials/smart-contract-deployment/foundry

