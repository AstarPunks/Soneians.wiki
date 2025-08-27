Soneiumメインネットとテストネット(Minato)について比較調査します。
この調査のためのインスピレーションを与えてくれたs.k broに感謝します。

<img width="1108" height="515" alt="image" src="https://github.com/user-attachments/assets/107077af-c59f-4da0-977e-0f703fa017b6" />

## 使用できるRPCモジュールの一覧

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

 * Public Mainnet RPC Serverではモジュール一覧を取得することは許可されていない
 * Public Minato RPC Serverではdebug以外のモジュールが許可されている
 * 独自構築したMinato nodeのRPCサーバでは全てのモジュールの使用が許可されている

## 独自構築したMinato nodeのRPCサーバで使用できるメソッドの一覧

### probe_methods.pyの用意

```
(.venv) admin@Soneians:~/soneium-minato-node$ cat probe_methods.py 
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Probe an EVM-compatible JSON-RPC endpoint and generate a Markdown table of supported methods.
Usage:
  python3 probe_methods.py [RPC_URL]
Defaults:
  RPC_URL = http://127.0.0.1:8545
Output:
  methods.md
"""
import sys, json, time
from typing import List, Tuple, Dict, Any
try:
    import requests
except Exception as e:
    print("This script requires the 'requests' library. Install with: pip install requests")
    raise

RPC_URL = sys.argv[1] if len(sys.argv) > 1 else "http://127.0.0.1:8545"
TIMEOUT = 8

def rpc_call(method: str, params: list = None) -> Dict[str, Any]:
    payload = {"jsonrpc":"2.0","id":1,"method":method,"params": params or []}
    try:
        r = requests.post(RPC_URL, json=payload, timeout=TIMEOUT)
        r.raise_for_status()
        obj = r.json()
        # If node returns non-JSON, raise:
        if not isinstance(obj, dict):
            return {"exists": False, "error": {"code": "NONJSON", "message": str(obj)[:200]}}
        if "error" in obj:
            code = obj["error"].get("code")
            return {"exists": (code != -32601), "error": obj["error"]}
        return {"exists": True, "result": obj.get("result")}
    except Exception as e:
        return {"exists": False, "error": {"code": "HTTP", "message": str(e)}}

# Try to get available modules (helps skip irrelevant prefixes)
modules = {}
mods = rpc_call("rpc_modules")
if mods.get("exists") and isinstance(mods.get("result"), dict):
    modules = mods["result"]

def module_enabled_for(method: str) -> bool:
    prefix = method.split("_", 1)[0]
    if prefix in modules:
        return True
    # Some nodes omit "rpc" in modules but still forward; be permissive
    return True

# ---- CATALOGS ----
WEB3: List[str] = [
    "web3_clientVersion",
    "web3_sha3",
]

NET: List[str] = [
    "net_version",
    "net_listening",
    "net_peerCount",
]

# EIP-1474 core + widely implemented extras
ETH: List[str] = [
    # Chain / block / gas
    "eth_chainId",
    "eth_blockNumber",
    "eth_syncing",
    "eth_gasPrice",
    "eth_feeHistory",
    "eth_maxPriorityFeePerGas",
    # State / account
    "eth_getBalance",
    "eth_getStorageAt",
    "eth_getTransactionCount",
    "eth_getCode",
    # Calls / tx
    "eth_call",
    "eth_estimateGas",
    "eth_sendRawTransaction",
    # Blocks
    "eth_getBlockByHash",
    "eth_getBlockByNumber",
    "eth_getUncleCountByBlockHash",
    "eth_getUncleCountByBlockNumber",
    "eth_getUncleByBlockHashAndIndex",
    "eth_getUncleByBlockNumberAndIndex",
    # Transactions
    "eth_getTransactionByHash",
    "eth_getTransactionByBlockHashAndIndex",
    "eth_getTransactionByBlockNumberAndIndex",
    "eth_getTransactionReceipt",
    # Logs / filters
    "eth_getLogs",
    "eth_newFilter",
    "eth_newBlockFilter",
    "eth_newPendingTransactionFilter",
    "eth_getFilterChanges",
    "eth_getFilterLogs",
    "eth_uninstallFilter",
    # Useful but impl-dependent
    "eth_createAccessList",
    "eth_getProof",
    # Common extra (non-standard but popular)
    "eth_protocolVersion",
    "eth_getBlockReceipts",
]

TXPOOL: List[str] = [
    "txpool_status",
    "txpool_content",
    "txpool_inspect",
    # Geth extra
    "txpool_contentFrom",
]

# A broad set of geth debug RPCs (some require special flags; availability varies by build/version)
DEBUG: List[str] = [
    # Tracing
    "debug_traceTransaction",
    "debug_traceCall",
    "debug_traceBlockByHash",
    "debug_traceBlockByNumber",
    "debug_storageRangeAt",
    "debug_accountRange",
    # Chain / raw data
    "debug_getRawBlock",
    "debug_getRawHeader",
    "debug_getRawReceipts",
    "debug_getRawTransaction",
    "debug_getBadBlocks",
    "debug_dumpBlock",
    "debug_setHead",
    # Profiling / metrics (often restricted in prod)
    "debug_cpuProfile",
    "debug_startCPUProfile",
    "debug_stopCPUProfile",
    "debug_goTrace",
    "debug_startGoTrace",
    "debug_stopGoTrace",
    "debug_blockProfile",
    "debug_writeBlockProfile",
    "debug_memStats",
    "debug_gcStats",
    "debug_verbosity",
    "debug_vmodule",
    # Misc (impl/version-dependent; may not exist on all builds)
    "debug_preimage",
]

CATALOG: List[Tuple[str, str]] = []
CATALOG += [(m, "web3") for m in WEB3]
CATALOG += [(m, "net") for m in NET]
CATALOG += [(m, "eth") for m in ETH]
CATALOG += [(m, "txpool") for m in TXPOOL]
CATALOG += [(m, "debug") for m in DEBUG]

rows: List[Tuple[str, str, str, str]] = []
for method, group in CATALOG:
    if not module_enabled_for(method):
        rows.append((group, method, "❌", "module disabled"))
        continue
    res = rpc_call(method, [])
    if res.get("exists"):
        status = "✅"
        note = ""
        if res.get("error") and res["error"].get("code") != -32601:
            # Param errors imply method exists but params missing; we don't need the details here.
            note = "exists (param error expected)"
    else:
        status = "❌"
        err = res.get("error", {})
        note = f"unavailable: {err.get('code')} {err.get('message', '')}".strip()
    rows.append((group, method, status, note))

# Write Markdown
rows_sorted = sorted(rows, key=lambda r: (r[0], r[1]))
lines = []
lines.append(f"# RPC Method Availability for {RPC_URL}")
lines.append("")
lines.append("| Module | Method | Available | Note |")
lines.append("|---|---|:---:|---|")
for g, m, ok, note in rows_sorted:
    note = (note or "").replace("|", "\\|")
    lines.append(f"| {g} | `{m}` | {ok} | {note} |")

with open("methods.md", "w", encoding="utf-8") as f:
    f.write("\n".join(lines))

print("Wrote methods.md")
print("Done.")
```

### probe_methods.pyの実行

```
admin@Soneians:~/soneium-minato-node$ pyenv versions
* system (set by /home/admin/.anyenv/envs/pyenv/version)
  3.9.5
admin@Soneians:~/soneium-minato-node$ pyenv local 3.9.5
admin@Soneians:~/soneium-minato-node$ python -m venv .venv
(.venv) admin@Soneians:~/soneium-minato-node$ python -V
Python 3.9.5
(.venv) admin@Soneians:~/soneium-minato-node$ pip install requests
(.venv) admin@Soneians:~/soneium-minato-node$ python probe_methods.py http://127.0.0.1:8545
Wrote methods.md
Done.
```

### 使用可能なメソッドのテーブル一覧

| Module | Method | Available | Note |
|---|---|:---:|---|
| debug | `debug_accountRange` | ✅ | exists (param error expected) |
| debug | `debug_blockProfile` | ✅ | exists (param error expected) |
| debug | `debug_cpuProfile` | ✅ | exists (param error expected) |
| debug | `debug_dumpBlock` | ✅ | exists (param error expected) |
| debug | `debug_gcStats` | ✅ |  |
| debug | `debug_getBadBlocks` | ✅ |  |
| debug | `debug_getRawBlock` | ✅ | exists (param error expected) |
| debug | `debug_getRawHeader` | ✅ | exists (param error expected) |
| debug | `debug_getRawReceipts` | ✅ | exists (param error expected) |
| debug | `debug_getRawTransaction` | ✅ | exists (param error expected) |
| debug | `debug_goTrace` | ✅ | exists (param error expected) |
| debug | `debug_memStats` | ✅ |  |
| debug | `debug_preimage` | ✅ | exists (param error expected) |
| debug | `debug_setHead` | ✅ | exists (param error expected) |
| debug | `debug_startCPUProfile` | ✅ | exists (param error expected) |
| debug | `debug_startGoTrace` | ✅ | exists (param error expected) |
| debug | `debug_stopCPUProfile` | ✅ | exists (param error expected) |
| debug | `debug_stopGoTrace` | ✅ | exists (param error expected) |
| debug | `debug_storageRangeAt` | ✅ | exists (param error expected) |
| debug | `debug_traceBlockByHash` | ✅ | exists (param error expected) |
| debug | `debug_traceBlockByNumber` | ✅ | exists (param error expected) |
| debug | `debug_traceCall` | ✅ | exists (param error expected) |
| debug | `debug_traceTransaction` | ✅ | exists (param error expected) |
| debug | `debug_verbosity` | ✅ | exists (param error expected) |
| debug | `debug_vmodule` | ✅ | exists (param error expected) |
| debug | `debug_writeBlockProfile` | ✅ | exists (param error expected) |
| eth | `eth_blockNumber` | ✅ |  |
| eth | `eth_call` | ✅ | exists (param error expected) |
| eth | `eth_chainId` | ✅ |  |
| eth | `eth_createAccessList` | ✅ | exists (param error expected) |
| eth | `eth_estimateGas` | ✅ | exists (param error expected) |
| eth | `eth_feeHistory` | ✅ | exists (param error expected) |
| eth | `eth_gasPrice` | ✅ |  |
| eth | `eth_getBalance` | ✅ | exists (param error expected) |
| eth | `eth_getBlockByHash` | ✅ | exists (param error expected) |
| eth | `eth_getBlockByNumber` | ✅ | exists (param error expected) |
| eth | `eth_getBlockReceipts` | ✅ | exists (param error expected) |
| eth | `eth_getCode` | ✅ | exists (param error expected) |
| eth | `eth_getFilterChanges` | ✅ | exists (param error expected) |
| eth | `eth_getFilterLogs` | ✅ | exists (param error expected) |
| eth | `eth_getLogs` | ✅ | exists (param error expected) |
| eth | `eth_getProof` | ✅ | exists (param error expected) |
| eth | `eth_getStorageAt` | ✅ | exists (param error expected) |
| eth | `eth_getTransactionByBlockHashAndIndex` | ✅ | exists (param error expected) |
| eth | `eth_getTransactionByBlockNumberAndIndex` | ✅ | exists (param error expected) |
| eth | `eth_getTransactionByHash` | ✅ | exists (param error expected) |
| eth | `eth_getTransactionCount` | ✅ | exists (param error expected) |
| eth | `eth_getTransactionReceipt` | ✅ | exists (param error expected) |
| eth | `eth_getUncleByBlockHashAndIndex` | ✅ | exists (param error expected) |
| eth | `eth_getUncleByBlockNumberAndIndex` | ✅ | exists (param error expected) |
| eth | `eth_getUncleCountByBlockHash` | ✅ | exists (param error expected) |
| eth | `eth_getUncleCountByBlockNumber` | ✅ | exists (param error expected) |
| eth | `eth_maxPriorityFeePerGas` | ✅ |  |
| eth | `eth_newBlockFilter` | ✅ |  |
| eth | `eth_newFilter` | ✅ | exists (param error expected) |
| eth | `eth_newPendingTransactionFilter` | ✅ |  |
| eth | `eth_protocolVersion` | ❌ | unavailable: -32601 the method eth_protocolVersion does not exist/is not available |
| eth | `eth_sendRawTransaction` | ✅ | exists (param error expected) |
| eth | `eth_syncing` | ✅ |  |
| eth | `eth_uninstallFilter` | ✅ | exists (param error expected) |
| net | `net_listening` | ✅ |  |
| net | `net_peerCount` | ✅ |  |
| net | `net_version` | ✅ |  |
| txpool | `txpool_content` | ✅ |  |
| txpool | `txpool_contentFrom` | ✅ | exists (param error expected) |
| txpool | `txpool_inspect` | ✅ |  |
| txpool | `txpool_status` | ✅ |  |
| web3 | `web3_clientVersion` | ✅ |  |
| web3 | `web3_sha3` | ✅ | exists (param error expected) |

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


# 参考文献

 * [How to set up Soneium Minato node](https://github.com/AstarPunks/Soneians/wiki/How-to-set-up-Soneium-Minato-node)
 * [How to claim Minato ETH on Soneium Minato (alchemy faucet method)](https://github.com/AstarPunks/Soneians/wiki/How-to-claim-Minato-ETH-on-Soneium-Minato-(alchemy-faucet-method))
 * [How to deploy a contract to Sonieum Minato using Foundry](https://github.com/AstarPunks/Soneians/wiki/How-to-deploy-a-contract-to-Sonieum-Minato-using-Foundry)
 * https://docs.soneium.org/docs/builders/overview
 * https://ethereum.org/en/developers/docs/apis/json-rpc/
 * https://github.com/ethereum/execution-apis
 * https://docs.optimism.io/operators/node-operators/json-rpc


