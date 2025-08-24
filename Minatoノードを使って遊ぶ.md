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
admin@Soneians:~$ curl -s -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}' | jq -r '.result'
0x79a
admin@Soneians:~$ printf "%d\n" 0x79a
1946
```

## Foundryを使って遊ぶ

### Foundryのインストール

```
admin@Soneians:~$ curl -L https://foundry.paradigm.xyz | bash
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

### hello-foundryプロジェクトの作成

```
admin@Soneians:~$ forge init hello-foundry
Initializing /home/admin/hello-foundry...
Installing forge-std in /home/admin/hello-foundry/lib/forge-std (url: Some("https://github.com/foundry-rs/forge-std"), tag: None)
Cloning into '/home/admin/hello-foundry/lib/forge-std'...
remote: Enumerating objects: 2201, done.
remote: Counting objects: 100% (1043/1043), done.
remote: Compressing objects: 100% (147/147), done.
remote: Total 2201 (delta 964), reused 899 (delta 896), pack-reused 1158 (from 2)
Receiving objects: 100% (2201/2201), 723.85 KiB | 20.11 MiB/s, done.
Resolving deltas: 100% (1479/1479), done.
    Installed forge-std tag=v1.10.0@8bbcf6e3f8f62f419e5429a0bd89331c85c37824
    Initialized forge project
admin@Soneians:~$ cd hello-foundry
admin@Soneians:~/hello-foundry$ tree
.
├── README.md
├── foundry.lock
├── foundry.toml
├── lib
│   └── forge-std
│       ├── CONTRIBUTING.md
│       ├── LICENSE-APACHE
│       ├── LICENSE-MIT
│       ├── README.md
│       ├── foundry.toml
│       ├── package.json
│       ├── scripts
│       │   └── vm.py
│       ├── src
│       │   ├── Base.sol
│       │   ├── Script.sol
│       │   ├── StdAssertions.sol
│       │   ├── StdChains.sol
│       │   ├── StdCheats.sol
│       │   ├── StdConstants.sol
│       │   ├── StdError.sol
│       │   ├── StdInvariant.sol
│       │   ├── StdJson.sol
│       │   ├── StdMath.sol
│       │   ├── StdStorage.sol
│       │   ├── StdStyle.sol
│       │   ├── StdToml.sol
│       │   ├── StdUtils.sol
│       │   ├── Test.sol
│       │   ├── Vm.sol
│       │   ├── console.sol
│       │   ├── console2.sol
│       │   ├── interfaces
│       │   │   ├── IERC1155.sol
│       │   │   ├── IERC165.sol
│       │   │   ├── IERC20.sol
│       │   │   ├── IERC4626.sol
│       │   │   ├── IERC6909.sol
│       │   │   ├── IERC721.sol
│       │   │   ├── IERC7540.sol
│       │   │   ├── IERC7575.sol
│       │   │   └── IMulticall3.sol
│       │   └── safeconsole.sol
│       └── test
│           ├── CommonBase.t.sol
│           ├── StdAssertions.t.sol
│           ├── StdChains.t.sol
│           ├── StdCheats.t.sol
│           ├── StdConstants.t.sol
│           ├── StdError.t.sol
│           ├── StdJson.t.sol
│           ├── StdMath.t.sol
│           ├── StdStorage.t.sol
│           ├── StdStyle.t.sol
│           ├── StdToml.t.sol
│           ├── StdUtils.t.sol
│           ├── Vm.t.sol
│           ├── compilation
│           │   ├── CompilationScript.sol
│           │   ├── CompilationScriptBase.sol
│           │   ├── CompilationTest.sol
│           │   └── CompilationTestBase.sol
│           └── fixtures
│               ├── broadcast.log.json
│               ├── test.json
│               └── test.toml
├── script
│   └── Counter.s.sol
├── src
│   └── Counter.sol
└── test
    └── Counter.t.sol

12 directories, 61 files
```

### Hello Worldコントラクトの作成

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

### デプロイスクリプトを用意

```
admin@Soneians:~/hello-foundry$ cat script/HelloWorld.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Script.sol";
import {HelloWorld} from "../src/HelloWorld.sol";

contract HelloWorldScript is Script {
    function run() external {
        // 環境変数 PRIVATE_KEY を読む
        uint256 deployerKey = vm.envUint("PRIVATE_KEY");

        vm.startBroadcast(deployerKey);
        HelloWorld hw = new HelloWorld("Hello, Soneium!");
        vm.stopBroadcast();

        console2.log("HelloWorld deployed at:", address(hw));
    }
}
```

### foundry.toml を整える

```
admin@Soneians:~/hello-foundry$ cat foundry.toml 
[profile.default]
src = "src"
out = "out"
libs = ["lib"]

[rpc_endpoints]
minato = "http://127.0.0.1:8545"

[default]
chain_id = 1946

# See more config options https://github.com/foundry-rs/foundry/blob/master/crates/config/README.md#all-options
```

# 参考文献

 * https://docs.soneium.org/docs/learn/tutorials/smart-contract-deployment/foundry

