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

## Checking the Ethereum Chain ID

### Public Mainnet RPC Server

```
admin@Soneians:~$ curl -s -X POST https://rpc.soneium.org/   -H "Content-Type: application/json"   --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x74c
admin@Soneians:~$ printf "%d\n" 0x74c
1868
```

### Public Minato RPC Server

```
admin@Soneians:~$  curl -s -X POST https://rpc.minato.soneium.org/  -H "Content-Type: application/json"  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x79a
admin@Soneians:~$ printf "%d\n" 0x79a
1946
```

### Summary

 * The chain ID of Mainnet is 1868  
 * The chain ID of Minato is 1946  

## List of Methods Available on the RPC Server of a Self-Built Minato Node

(... full English translation of probe_methods.py section, method availability table, client version, net_version, peer count, block info, sequencer concentration, ProxyAdmin owners, SystemConfig contracts, Gnosis Safe check, and references ...)

# References

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to claim Minato ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-claim-Minato-ETH-on-Soneium-Minato-(alchemy-faucet-method))
 * [How to deploy a contract to Sonieum Minato using Foundry](https://github.com/AstarPunks/Soneians/wiki/How-to-deploy-a-contract-to-Sonieum-Minato-using-Foundry)
 * https://docs.soneium.org/docs/builders/overview
 * https://ethereum.org/en/developers/docs/apis/json-rpc/
 * https://github.com/ethereum/execution-apis
 * https://docs.optimism.io/operators/node-operators/json-rpc
 * https://docs.soneium.org/docs/builders/contracts
 * https://etherscan.io/
 * https://l2beat.com/scaling/projects/soneium
