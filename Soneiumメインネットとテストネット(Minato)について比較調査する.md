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
