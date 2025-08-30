
## Hardhat v3 と Foundry の比較

| 項目        | Hardhat v3 (toolbox-viem)           | Foundry (forge/anvil/cast)        |
|-------------|-------------------------------------|-----------------------------------|
| ベース言語   | Node.js（設定はTS/JS）、実行は **viem** | Rust（ただし使うのは Solidity）        |
| テスト言語   | **Solidity（標準サポート）**、JS/TS も可 | Solidity そのもの                     |
| ローカルノード | `npx hardhat node`（edrベース）       | `anvil`                           |
| 実行速度     | v2より高速化したが Rust には劣る          | **爆速**（コンパイル/実行が超速い）         |
| プラグイン   | v2より整理された。Ignition非推奨、**viem標準** | 少ないが標準機能が強力（fuzz, snapshot） |
| 学習カーブ   | JS経験者にもやさしい。**Solidityテストも書ける** | Solidity漬けになる。Rust文化がベース        |
| フロント連携 | React / Next.js / wagmi / viem と相性◎ | 単体利用が中心。フロントは別で準備            |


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
admin@Soneians:~/hardhat-playground$ npm install --save-dev hardhat dotenv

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
// hardhat.config.ts
import "dotenv/config";
import type { HardhatUserConfig } from "hardhat/config";
import hardhatToolboxViem from "@nomicfoundation/hardhat-toolbox-viem";

const config: HardhatUserConfig = {
  plugins: [hardhatToolboxViem],

  solidity: {
    profiles: {
      default: { version: "0.8.28" },
      production: {
        version: "0.8.28",
        settings: { optimizer: { enabled: true, runs: 200 } },
      },
    },
  },

  networks: {
    hardhatMainnet: { type: "edr-simulated", chainType: "l1" },
    hardhatOp:      { type: "edr-simulated", chainType: "op" },

    hardhat18545: {
      type: "http",
      chainType: "l1",
      url: "http://127.0.0.1:18545",
      chainId: 31337,
      accounts: process.env.HARDHAT18545_PRIVATE_KEY
        ? [process.env.HARDHAT18545_PRIVATE_KEY]
        : [],
    },

    minato: {
      type: "http",
      chainType: "generic",
      url: "http://127.0.0.1:8545",
      chainId: 1946,
      accounts: process.env.MINATO_PRIVATE_KEY
        ? [process.env.MINATO_PRIVATE_KEY]
        : [],
    },
  },
};

export default config;
```

### .envを用意する

```
admin@Soneians:~/hardhat-playground$ cat .env
HARDHAT18545_PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
MINATO_PRIVATE_KEY=0x[SECRET]
```

### Hardhatがデフォルトで用意したコントラクトを確認する

```
admin@Soneians:~/hardhat-playground$ cat contracts/Counter.sol
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.28;

contract Counter {
  uint public x;

  event Increment(uint by);

  function inc() public {
    x++;
    emit Increment(1);
  }

  function incBy(uint by) public {
    require(by > 0, "incBy: increment should be positive");
    x += by;
    emit Increment(by);
  }
}
```

### デプロイスクリプトを用意する

```
admin@Soneians:~/hardhat-playground$ cat scripts/deployCounter.ts
// scripts/deployCounter.ts
import hre from "hardhat";

async function main() {
  // v3 の推奨パターン：network.connect() から viem を取得
  const { viem } = await hre.network.connect();

  // 引数なしで Counter をデプロイ
  const counter = await viem.deployContract("Counter", []);
  console.log("Counter deployed at:", counter.address);

  // 読み取り: x()
  console.log("x =", (await counter.read.x()).toString());

  // 書き込み: inc() → incBy(5)
  const tx1 = await counter.write.inc();
  console.log("inc() tx:", tx1);

  const tx2 = await counter.write.incBy([5n]); // viemは基本bigint
  console.log("incBy(5) tx:", tx2);

  // 再度読み取り
  console.log("x after =", (await counter.read.x()).toString());
}

main().catch((e) => { console.error(e); process.exit(1); });
```

### コントラクトをコンパイルする

```
admin@Soneians:~/hardhat-playground$ npx hardhat compile
Compiling your Solidity contracts...
Compiled 1 Solidity file with solc 0.8.28 (evm target: cancun)
```

### テストの実行

```
admin@Soneians:~/hardhat-playground$ npx hardhat test solidity
Compiling your Solidity contracts...

Nothing to compile
Running Solidity tests

  contracts/Counter.t.sol:CounterTest
    ✔ test_InitialValue()
    ✔ test_IncByZero()
    ✔ testFuzz_Inc(uint8) (runs: 256)


  3 passing
```

### Hardhatのローカルノードにコントラクトをデプロイする

```
admin@Soneians:~/hardhat-playground$ npx hardhat run scripts/deployCounter.ts --network hardhat18545
Compiling your Solidity contracts...

Nothing to compile

Counter deployed at: 0xcf7ed3acca5a467e9e704c703e8d87f634fb0fc9
x = 0
inc() tx: 0x602079f3def639f893e4f1304cd1a55a558aa6d867a44711be4c526c28ca4e9e
incBy(5) tx: 0xf578ea46f71eca6ce627f60d93bc9faa2b3335d219a8ecd99e5e19deecccb688
x after = 6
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
 * https://github.com/Soneium/soneium-examples/tree/main/smart-contracts/nft-hardhat

 