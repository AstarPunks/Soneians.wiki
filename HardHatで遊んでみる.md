
## HardhatとFoundryの比較

| 項目      | Hardhat              | Foundry (forge/anvil/cast) |
| ------- | -------------------- | -------------------------- |
| ベース言語   | JS/TS (Node.js)      | Rust（使うのはSolidity）         |
| テスト言語   | JS/TS + ethers.js    | Solidity そのもの              |
| ローカルノード | `npx hardhat node`   | `anvil`                    |
| 実行速度    | 普通                   | **めちゃ速い**                  |
| プラグイン   | 豊富                   | 少ないが標準機能が強力                |
| 学習カーブ   | JS経験者にやさしい           | Solidity漬けになるがRust色は強め     |
| フロント連携  | React, Next.js と相性よし | 単体利用が中心。フロントは別で準備          |

 * HardHatはdapps開発に向いており、Foundryは速度重視で低レイヤーの研究に向いている

## Node.jsをanyenvでインストールする

```
admin@Soneians:~$ anyenv install nodenv
admin@Soneians:~$ exec $SHELL -l
admin@Soneians:~$ nodenv install 22.19.0
admin@Soneians:~$ nodenv global 22.19.0
admin@Soneians:~$ node -v
v22.19.0
admin@Soneians:~$ npm -v
10.9.3
```

## HardHat入門

### 作業用ディレクトリの作成

```
admin@Soneians:~$ mkdir hardhat-playground && cd hardhat-playground
admin@Soneians:~/hardhat-playground$ 
```

### Hardhatをインストールする

```
admin@Soneians:~/hardhat-playground$ npm install --save-dev hardhat

added 57 packages in 2s

14 packages are looking for funding
  run `npm fund` for details
```

### HardHatを初期化する

```
admin@Soneians:~/hardhat-playground$ npx hardhat --init

 █████  █████                         ███  ███                  ███      ██████
░░███  ░░███                         ░███ ░███                 ░███     ███░░███
 ░███   ░███   ██████  ████████   ███████ ░███████    ██████  ███████  ░░░  ░███
 ░██████████  ░░░░░███░░███░░███ ███░░███ ░███░░███  ░░░░░███░░░███░      ████░
 ░███░░░░███   ███████ ░███ ░░░ ░███ ░███ ░███ ░███   ███████  ░███      ░░░░███
 ░███   ░███  ███░░███ ░███     ░███ ░███ ░███ ░███  ███░░███  ░███ ███ ███ ░███
 █████  █████░░███████ █████    ░░███████ ████ █████░░███████  ░░█████ ░░██████
░░░░░  ░░░░░  ░░░░░░░ ░░░░░      ░░░░░░░ ░░░░ ░░░░░  ░░░░░░░    ░░░░░   ░░░░░░

👷 Welcome to Hardhat v3.0.3 👷

✔ Which version of Hardhat would you like to use? · hardhat-3
✔ Where would you like to initialize the project?

Please provide either a relative or an absolute path: · .
✔ What type of project would you like to initialize? · node-test-runner-viem
✔ Hardhat only supports ESM projects. Would you like to change "./package.json" to turn your project into ESM? (Y/n) · true

✨ Template files copied ✨
✔ You need to install the necessary dependencies using the following command:
npm install --save-dev "@nomicfoundation/hardhat-toolbox-viem@^5.0.0" "@nomicfoundation/hardhat-ignition@^3.0.0" "@types/node@^22.8.5" "forge-std@foundry-rs/forge-std#v1.9.4" "typescript@~5.8.0" "viem@^2.30.0"

Do you want to run it now? (Y/n) · true

npm install --save-dev "@nomicfoundation/hardhat-toolbox-viem@^5.0.0" "@nomicfoundation/hardhat-ignition@^3.0.0" "@types/node@^22.8.5" "forge-std@foundry-rs/forge-std#v1.9.4" "typescript@~5.8.0" "viem@^2.30.0"

added 110 packages, and audited 168 packages in 29s

54 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
✨ Dependencies installed ✨
Give Hardhat a star on Github if you're enjoying it! ⭐️✨

     https://github.com/NomicFoundation/hardhat
```

### コンパイル

```
admin@Soneians:~/hardhat-playground$ npx hardhat compile
Compiling your Solidity contracts...
Downloading solc 0.8.28
Downloading solc 0.8.28 (WASM build)
Compiled 1 Solidity file with solc 0.8.28 (evm target: cancun)
```

### テスト実行

```
admin@Soneians:~/hardhat-playground$ npx hardhat test
Compiling your Solidity contracts...

Nothing to compile

Running Solidity tests

  contracts/Counter.t.sol:CounterTest
    ✔ test_InitialValue()
    ✔ test_IncByZero()
    ✔ testFuzz_Inc(uint8) (runs: 256)


  3 passing

Running node:test tests

  Counter
    ✔ Should emit the Increment event when calling the inc() function
    ✔ The sum of the Increment events should match the current value


  2 passing (1761ms)
```

### ローカルノードの起動

 * デフォルトではport 8545でポートをopenしようとするが、minato nodeと共存させるため、port 18545でオープンした。

```
admin@Soneians:~/hardhat-playground$ npx hardhat node --port 18545
Started HTTP and WebSocket JSON-RPC server at http://127.0.0.1:18545/

Accounts
========

WARNING: Funds sent on live network to accounts with publicly known private keys WILL BE LOST.

Account #0:  0xf39fd6e51aad88f6f4ce6ab8827279cfffb92266 (10000 ETH)
Private Key: 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80

Account #1:  0x70997970c51812dc3a010c7d01b50e0d17dc79c8 (10000 ETH)
Private Key: 0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d

Account #2:  0x3c44cdddb6a900fa2b585dd299e03d12fa4293bc (10000 ETH)
Private Key: 0x5de4111afa1a4b94908f83103eb1f1706367c2e68ca870fc3fb9a804cdab365a
```

### ローカルノードの起動確認

```
admin@Soneians:~$ curl -s -X POST http://127.0.0.1:18545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
{"jsonrpc":"2.0","id":1,"result":"0x7a69"}
admin@Soneians:~$ printf "%d\n" 0x7a69
31337
```

31337が返ってきた場合は起動が成功している。ヽ(´ー`)ノ

### hardhat.config.tsを編集する

 * hardhat18545とminatoネットワークを追加する

```
admin@Soneians:~/hardhat-playground$ cat hardhat.config.ts
import type { HardhatUserConfig } from "hardhat/config";

import hardhatToolboxViemPlugin from "@nomicfoundation/hardhat-toolbox-viem";
import { configVariable } from "hardhat/config";

const config: HardhatUserConfig = {
  plugins: [hardhatToolboxViemPlugin],
  solidity: {
    profiles: {
      default: {
        version: "0.8.28",
      },
      production: {
        version: "0.8.28",
        settings: {
          optimizer: {
            enabled: true,
            runs: 200,
          },
        },
      },
    },
  },
  networks: {
    hardhatMainnet: {
      type: "edr-simulated",
      chainType: "l1",
    },
    hardhatOp: {
      type: "edr-simulated",
      chainType: "op",
    },
    sepolia: {
      type: "http",
      chainType: "l1",
      url: configVariable("SEPOLIA_RPC_URL"),
      accounts: [configVariable("SEPOLIA_PRIVATE_KEY")],
    },
    hardhat18545: {
      type: "http",
      chainType: "l1",
      url: "http://127.0.0.1:18545",
      chainId: 31337,
      accounts: [configVariable("HARDHAT18545_PRIVATE_KEY")],
    },
    minato: {
      type: "http",
      chainType: "l2",
      url: "http://127.0.0.1:8545",
    　chainId: 1946,
      accounts: [configVariable("MINATO_PRIVATE_KEY")],
    },
  },
};

export default config;
```

### .envを用意する

```
admin@Soneians:~/hardhat-playground$ cat .env
HARDHAT18545_PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

```
npm i -D @nomicfoundation/hardhat-ignition
```



# 参考文献

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to claim Minato ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-claim-Minato-ETH-on-Soneium-Minato-(alchemy-faucet-method))
 * [How to deploy a contract to Sonieum Minato using Foundry](https://github.com/AstarPunks/Soneians/wiki/How-to-deploy-a-contract-to-Sonieum-Minato-using-Foundry)
 * [Comparative investigation of the chain information of the Soneium mainnet and testnet (Minato)](https://github.com/AstarPunks/Soneians/wiki/Comparative-investigation-of-the-chain-information-of-the-Soneium-mainnet-and-testnet-(Minato))
 * https://github.com/NomicFoundation/hardhat
 * https://nomic.foundation/
 * https://github.com/NomicFoundation/slang
 * https://docs.soneium.org/docs/learn/tutorials/deploying-an-nft-dapp/deploying-an-nft-with-hardhat
 * https://docs.soneium.org/docs/learn/tutorials/smart-contract-deployment/hardhat