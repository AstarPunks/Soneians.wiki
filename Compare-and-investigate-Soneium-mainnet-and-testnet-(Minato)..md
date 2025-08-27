# Comparative Investigation of the Soneium Mainnet and Testnet (Minato)

Thanks to s.k bro for providing the inspiration for this investigation.  

<img width="1108" height="515" alt="image" src="https://github.com/user-attachments/assets/107077af-c59f-4da0-977e-0f703fa017b6" />

## List of Available RPC Modules

### Public Mainnet RPC Server

```
admin@Soneians:~$ curl -X POST https://rpc.soneium.org   -H "Content-Type: application/json"   --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"error":{"code":-32601,"message":"Method not found"}}
```

### Public Minato RPC Server

```
admin@Soneians:~$ curl -X POST https://rpc.minato.soneium.org   -H "Content-Type: application/json"   --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":{"eth":"1.0","net":"1.0","rpc":"1.0","txpool":"1.0","web3":"1.0"}}
```

### RPC Server of a Self-Built Minato Node

```
admin@Soneians:~$ curl -X POST http://127.0.0.1:8545   -H "Content-Type: application/json"   --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":{"debug":"1.0","eth":"1.0","net":"1.0","rpc":"1.0","txpool":"1.0","web3":"1.0"}}
```

### Summary

 * Retrieving the module list is not allowed on the Public Mainnet RPC Server  
 * On the Public Minato RPC Server, all modules except `debug` are allowed  
 * On the RPC server of a self-built Minato node, all modules are allowed  
