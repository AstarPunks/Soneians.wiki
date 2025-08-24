## Preparation

Before reading this wiki, please check the following wikis.  
If you have completed the steps in them, you already have a fully synchronized Minato node and Minato ETH.

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to prepare test ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-prepare-test-ETH-on-Soneium-Minato-(alchemy-faucet-method))

## Pre-checks

### Check node synchronization status

 * If the result returns false, synchronization is complete.

```
admin@Soneians:~/soneium-minato-node$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":false}
```

### Check if your wallet has Minato ETH

 * Confirm via your own RPC that your wallet holds 0.1 ETH.

```
admin@Soneians:~/soneium-minato-node$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_getBalance","params":["WALLET_ADDRESS","latest"],"id":1}'
{"jsonrpc":"2.0","id":1,"result":"0x16345785d8a0000"}
admin@Soneians:~/soneium-minato-node$ python3 -c 'print(int("0x16345785d8a0000",16)/1e18)'
0.1
```

### Check the Minato chain ID

```
admin@Soneians:~$ curl -s -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x79a
admin@Soneians:~$ printf "%d\n" 0x79a
1946
```

## Deploying a contract to Minato node using Foundry

### Install Foundry

```
admin@Soneians:~$ curl -L https://foundry.paradigm.xyz | bash
...
admin@Soneians:~/foundry$ exec $SHELL -l
admin@Soneians:~/foundry$ foundryup
...
```

### Create a hello-foundry project

```
admin@Soneians:~$ forge init hello-foundry
...
```

### Create Hello World contract

```
admin@Soneians:~/hello-foundry$ cat src/HelloWorld.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract HelloWorld {
    string private greeting;

    constructor(string memory _greeting) {
        greeting = _greeting;
    }

    function greet() external view returns (string memory) {
        return greeting;
    }

    function setGreeting(string calldata _greeting) external {
        greeting = _greeting;
    }
}
```

### Prepare deployment script

```
admin@Soneians:~/hello-foundry$ cat script/HelloWorld.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Script} from "forge-std/Script.sol";
import {console2} from "forge-std/console2.sol"; // ← added
import {HelloWorld} from "../src/HelloWorld.sol";

contract HelloWorldScript is Script {
    function run() external {
        uint256 deployerKey = vm.envUint("PRIVATE_KEY");

        vm.startBroadcast(deployerKey);
        HelloWorld hw = new HelloWorld("Hello, Soneium!");
        vm.stopBroadcast();

        console2.log("HelloWorld deployed at:", address(hw)); 
    }
}
```

### Adjust foundry.toml

```
admin@Soneians:~/hello-foundry$ cat foundry.toml 
[profile.default]
src = "src"
out = "out"
libs = ["lib"]
chain_id = 1946
```

### Configure .env with private key and RPC

 * Create `.env` file

```
admin@Soneians:~/hello-foundry$ cat .env 
PRIVATE_KEY=0x[secret key]
RPC_URL=http://127.0.0.1:8545
```

 * Load `.env`

```
admin@Soneians:~/hello-foundry$ set -a; source .env; set +a
```

### Compile & Deploy

```
admin@Soneians:~/hello-foundry$ forge build
...
admin@Soneians:~/hello-foundry$ forge script script/HelloWorld.s.sol:HelloWorldScript \
  --rpc-url $RPC_URL \
  --broadcast \
  --private-key $PRIVATE_KEY
...
HelloWorld deployed at: 0x4B3a4b61304B242D022362a5C80d7fBc7ab25459
...
ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.
```

### Verify operation

 * Execute contract

```
admin@Soneians:~/hello-foundry$ ADDR=0x4B3a4b61304B242D022362a5C80d7fBc7ab25459
admin@Soneians:~/hello-foundry$ cast call $ADDR "greet()(string)" --rpc-url $RPC_URL
"Hello, Soneium!"
```

 * Change contract state

```
admin@Soneians:~/hello-foundry$ cast send $ADDR "setGreeting(string)" "GM, Soneians!" --rpc-url $RPC_URL --private-key $PRIVATE_KEY
...
admin@Soneians:~/hello-foundry$ cast call $ADDR "greet()(string)" --rpc-url $RPC_URL
"GM, Soneians!"
```

# References

 * https://docs.soneium.org/docs/learn/tutorials/smart-contract-deployment/foundry
