
I would like to thank s.k bro for the inspiration for this investigation.ヽ(´ー`)ノ

 * https://discord.com/channels/1260952177917038725/1260952178604904523/1409544040982253628

<img width="1108" height="515" alt="image" src="https://github.com/user-attachments/assets/107077af-c59f-4da0-977e-0f703fa017b6" />

## List of Available RPC Modules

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

### Self-built Minato node RPC Server

```
admin@Soneians:~$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"rpc_modules","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":{"debug":"1.0","eth":"1.0","net":"1.0","rpc":"1.0","txpool":"1.0","web3":"1.0"}}
```

### Summary

 * Public Mainnet RPC Server does not allow retrieval of module list
 * Public Minato RPC Server allows all modules except debug
 * Self-built Minato node RPC Server allows use of all modules

## Ethereum Chain ID Verification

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

### Summary

 * Mainnet chain ID is 1868
 * Minato chain ID is 1946

## List of Available Methods on Self-built Minato node RPC Server

### Preparing probe_methods.py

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

### Running probe_methods.py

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

### Available Methods Table

| Module | Method                                                                                                                                      | Available | Note                                                                                |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------- | :-------: | ----------------------------------------------------------------------------------- |
| debug  | [`debug_accountRange`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_accountrange)                                |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_blockProfile`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_blockprofile)                                |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_cpuProfile`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_cpuprofile)                                    |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_dumpBlock`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_dumpblock)                                      |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_gcStats`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_gcstats)                                          |     ✅     |                                                                                     |
| debug  | [`debug_getBadBlocks`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_getbadblocks)                                |     ✅     |                                                                                     |
| debug  | [`debug_getRawBlock`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_getrawblock)                                  |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_getRawHeader`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_getrawheader)                                |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_getRawReceipts`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_getrawreceipts)                            |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_getRawTransaction`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_getrawtransaction)                      |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_goTrace`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_gotrace)                                          |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_memStats`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_memstats)                                        |     ✅     |                                                                                     |
| debug  | [`debug_preimage`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_preimage)                                        |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_setHead`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_sethead)                                          |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_startCPUProfile`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_startcpuprofile)                          |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_startGoTrace`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_startgotrace)                                |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_stopCPUProfile`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_stopcpuprofile)                            |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_stopGoTrace`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_stopgotrace)                                  |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_storageRangeAt`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_storagerangeat)                            |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_traceBlockByHash`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_traceblockbyhash)                        |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_traceBlockByNumber`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_traceblockbynumber)                    |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_traceCall`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_tracecall)                                      |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_traceTransaction`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_tracetransaction)                        |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_verbosity`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_verbosity)                                      |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_vmodule`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_vmodule)                                          |     ✅     | exists (param error expected)                                                       |
| debug  | [`debug_writeBlockProfile`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-debug#debug_writeblockprofile)                      |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_blockNumber`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_blocknumber)                                                 |     ✅     |                                                                                     |
| eth    | [`eth_call`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_call)                                                               |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_chainId`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_chainid)                                                         |     ✅     |                                                                                     |
| eth    | [`eth_createAccessList`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_createaccesslist)                                       |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_estimateGas`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_estimategas)                                                 |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_feeHistory`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_feehistory)                                                   |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_gasPrice`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_gasprice)                                                       |     ✅     |                                                                                     |
| eth    | [`eth_getBalance`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getbalance)                                                   |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getBlockByHash`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getblockbyhash)                                           |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getBlockByNumber`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getblockbynumber)                                       |     ✅     | exists (param error expected)                                                       |
| eth    | `eth_getBlockReceipts`                                                                                                                      |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getCode`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getcode)                                                         |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getFilterChanges`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getfilterchanges)                                       |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getFilterLogs`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getfilterlogs)                                             |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getLogs`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getlogs)                                                         |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getProof`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getproof)                                                       |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getStorageAt`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getstorageat)                                               |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getTransactionByBlockHashAndIndex`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_gettransactionbyblockhashandindex)     |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getTransactionByBlockNumberAndIndex`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_gettransactionbyblocknumberandindex) |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getTransactionByHash`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_gettransactionbyhash)                               |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getTransactionCount`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_gettransactioncount)                                 |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getTransactionReceipt`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_gettransactionreceipt)                             |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getUncleByBlockHashAndIndex`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getunclebyblockhashandindex)                 |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getUncleByBlockNumberAndIndex`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getunclebyblocknumberandindex)             |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getUncleCountByBlockHash`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getunclecountbyblockhash)                       |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_getUncleCountByBlockNumber`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_getunclecountbyblocknumber)                   |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_maxPriorityFeePerGas`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_maxpriorityfeepergas)                               |     ✅     |                                                                                     |
| eth    | [`eth_newBlockFilter`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_newblockfilter)                                           |     ✅     |                                                                                     |
| eth    | [`eth_newFilter`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_newfilter)                                                     |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_newPendingTransactionFilter`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_newpendingtransactionfilter)                 |     ✅     |                                                                                     |
| eth    | `eth_protocolVersion`                                                                                                                       |     ❌     | unavailable: -32601 the method eth\_protocolVersion does not exist/is not available |
| eth    | [`eth_sendRawTransaction`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_sendrawtransaction)                                   |     ✅     | exists (param error expected)                                                       |
| eth    | [`eth_syncing`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_syncing)                                                         |     ✅     |                                                                                     |
| eth    | [`eth_uninstallFilter`](https://ethereum.org/en/developers/docs/apis/json-rpc/#eth_uninstallfilter)                                         |     ✅     | exists (param error expected)                                                       |
| net    | [`net_listening`](https://ethereum.org/en/developers/docs/apis/json-rpc/#net_listening)                                                     |     ✅     |                                                                                     |
| net    | [`net_peerCount`](https://ethereum.org/en/developers/docs/apis/json-rpc/#net_peercount)                                                     |     ✅     |                                                                                     |
| net    | [`net_version`](https://ethereum.org/en/developers/docs/apis/json-rpc/#net_version)                                                         |     ✅     |                                                                                     |
| txpool | [`txpool_content`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-txpool#txpool_content)                                       |     ✅     |                                                                                     |
| txpool | [`txpool_contentFrom`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-txpool#txpool_contentfrom)                               |     ✅     | exists (param error expected)                                                       |
| txpool | [`txpool_inspect`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-txpool#txpool_inspect)                                       |     ✅     |                                                                                     |
| txpool | [`txpool_status`](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-txpool#txpool_status)                                         |     ✅     |                                                                                     |
| web3   | [`web3_clientVersion`](https://ethereum.org/en/developers/docs/apis/json-rpc/#web3_clientversion)                                           |     ✅     |                                                                                     |
| web3   | [`web3_sha3`](https://ethereum.org/en/developers/docs/apis/json-rpc/#web3_sha3)                                                             |     ✅     | exists (param error expected)                                                       |

## Client Version

```
(.venv) admin@Soneians:~$ for RPC in \
  https://rpc.soneium.org \
  https://rpc.minato.soneium.org \
  http://127.0.0.1:8545
do
  echo "== $RPC =="
  curl -s -X POST "$RPC" -H "Content-Type: application/json" \
    --data '{"jsonrpc":"2.0","method":"web3_clientVersion","params":[],"id":1}' \
  | jq -r '.result'
done
== https://rpc.soneium.org ==
Geth/v1.101511.0-stable-68075997/linux-amd64/go1.24.3
== https://rpc.minato.soneium.org ==
Geth/v1.101511.0-stable-68075997/linux-amd64/go1.24.3
== http://127.0.0.1:8545 ==
Geth/v1.101511.0-stable-68075997/linux-amd64/go1.24.3
```

### Summary

 * All clients use the same Geth/v1.101511.0-stable-68075997/linux-amd64/go1.24.3

## Network Version

### Public Mainnet RPC Server

```
 curl -X POST https://rpc.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"net_version","params":[],"id":67}'
{"jsonrpc":"2.0","id":67,"result":"1868"}
```

### Public Minato RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST https://rpc.minato.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"net_version","params":[],"id":67}'
{"jsonrpc":"2.0","id":67,"result":"1946"}
```

### Self-built Minato node RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"net_version","params":[],"id":67}'
{"jsonrpc":"2.0","id":67,"result":"1946"}
```

### Summary

 * net_version and eth_chainid return the same values

## P2P Connection Count

### Public Mainnet RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST https://rpc.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":"0x2b"}
(.venv) admin@Soneians:~$ printf "%d\n" 0x2b
43
```

### Public Minato RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST https://rpc.minato.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":"0x4"}
(.venv) admin@Soneians:~$ printf "%d\n" 0x4
4
```

### Self-built Minato node RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}'
{"jsonrpc":"2.0","id":1,"result":"0x3"}
(.venv) admin@Soneians:~$ printf "%d\n" 0x3
3
```

### Summary

 * Public Mainnet RPC Server has 43 peer connections
 * Public Minato RPC Server has 4 peer connections
 * Self-built Minato node RPC Server has 3 peer connections

## Block Information

### Public Mainnet RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST https://rpc.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0xA3B1C", false],"id":1}' | jq
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "baseFeePerGas": "0xfb",
    "blobGasUsed": "0x0",
    "difficulty": "0x0",
    "excessBlobGas": "0x0",
    "extraData": "0x",
    "gasLimit": "0x3938700",
    "gasUsed": "0xab72",
    "hash": "0xc88fa66c0a9480042a690670025679e1d815f3c044323bd19b2de90826131f10",
    "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "miner": "0x4200000000000000000000000000000000000011",
    "mixHash": "0x7656337e1bcfee94666fe9caa33b54f97b1621fdfff02578b8fcbaac78a27f0f",
    "nonce": "0x0000000000000000",
    "number": "0xa3b1c",
    "parentBeaconBlockRoot": "0x1f001a08db4819c261250fcddd8c0a9ed6fa439fd3d311167f2e9b5cefd25708",
    "parentHash": "0x9cca6798f66389d4247f9aa70389b49dcf5e7f79b2b93f2a1c56c47b964aae53",
    "receiptsRoot": "0xff4a43e2ac267ab1c1e91e0a863a7ba28865cca6ef1d6af5dc9209ce3cd68a04",
    "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
    "size": "0x347",
    "stateRoot": "0x9b79e60a1f84dc1f05abc9bc81c6668a299b642af0d597803f8b35d67f82d6a2",
    "timestamp": "0x6761ffd7",
    "transactions": [
      "0xf3098e4eaf093ed3138931fb96f8d6eea1ec38d703fabf91ad889378143f1e4b"
    ],
    "transactionsRoot": "0xde1104756ac3db2605faee112613a2cd5d3d78d5373a36b253d590074cc5a08d",
    "uncles": [],
    "withdrawals": [],
    "withdrawalsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"
  }
}
```

### Public Minato RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST https://rpc.minato.soneium.org \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0xA3B1C", false],"id":1}' | jq
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "baseFeePerGas": "0xfc",
    "blobGasUsed": "0x0",
    "difficulty": "0x0",
    "excessBlobGas": "0x0",
    "extraData": "0x",
    "gasLimit": "0x1c9c380",
    "gasUsed": "0xab5a",
    "hash": "0xf54eea9f4a6cb33cda4f1da1fa16196264df355d25d34df9cd141dcd3b80475e",
    "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "miner": "0x4200000000000000000000000000000000000011",
    "mixHash": "0x40ed0d91338a2d46b81f3c96162dd47b822154e4c7de05787b912c3b61c918f3",
    "nonce": "0x0000000000000000",
    "number": "0xa3b1c",
    "parentBeaconBlockRoot": "0x44124739b9b7e4928b8669686042fce6d8e36f5391dca3414337a901f3e58170",
    "parentHash": "0xd920b8ca1b0c33550a8e8d4d7f52e76affd4ef948dcc75b86957154f15ba17b2",
    "receiptsRoot": "0x5c101a09c804044bb9688818486c790b7c0a68b6f2f0f9178b1b00e9afbabf10",
    "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
    "size": "0x347",
    "stateRoot": "0xe3eeae75190fe23ed83221a852f5d94a5cf4eaf8224b7cd3e1e4d753023afc94",
    "timestamp": "0x66ca5218",
    "transactions": [
      "0xaacea9991cb584243ebb9c6359e105d3f5487d7b75cdb34d231d371980abd990"
    ],
    "transactionsRoot": "0xb6dd4cd27d79916158aeae7c8caa8472e01349f9cfe304e06bc84edab68c0274",
    "uncles": [],
    "withdrawals": [],
    "withdrawalsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"
  }
}
```

### Self-built Minato node RPC Server

```
(.venv) admin@Soneians:~$ curl -X POST http://127.0.0.1:8545 \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0xA3B1C", false],"id":1}' | jq
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "baseFeePerGas": "0xfc",
    "blobGasUsed": "0x0",
    "difficulty": "0x0",
    "excessBlobGas": "0x0",
    "extraData": "0x",
    "gasLimit": "0x1c9c380",
    "gasUsed": "0xab5a",
    "hash": "0xf54eea9f4a6cb33cda4f1da1fa16196264df355d25d34df9cd141dcd3b80475e",
    "logsBloom": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "miner": "0x4200000000000000000000000000000000000011",
    "mixHash": "0x40ed0d91338a2d46b81f3c96162dd47b822154e4c7de05787b912c3b61c918f3",
    "nonce": "0x0000000000000000",
    "number": "0xa3b1c",
    "parentBeaconBlockRoot": "0x44124739b9b7e4928b8669686042fce6d8e36f5391dca3414337a901f3e58170",
    "parentHash": "0xd920b8ca1b0c33550a8e8d4d7f52e76affd4ef948dcc75b86957154f15ba17b2",
    "receiptsRoot": "0x5c101a09c804044bb9688818486c790b7c0a68b6f2f0f9178b1b00e9afbabf10",
    "sha3Uncles": "0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347",
    "size": "0x347",
    "stateRoot": "0xe3eeae75190fe23ed83221a852f5d94a5cf4eaf8224b7cd3e1e4d753023afc94",
    "timestamp": "0x66ca5218",
    "transactions": [
      "0xaacea9991cb584243ebb9c6359e105d3f5487d7b75cdb34d231d371980abd990"
    ],
    "transactionsRoot": "0xb6dd4cd27d79916158aeae7c8caa8472e01349f9cfe304e06bc84edab68c0274",
    "uncles": [],
    "withdrawals": [],
    "withdrawalsRoot": "0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421"
  }
}
```

### Summary

The value "miner": "0x4200000000000000000000000000000000000011" is the same for all, but in OP Stack L2s, the miner (= coinbase) of each L2 block is the fixed pre-deployed SequencerFeeVault address 0x4200000000000000000000000000000000000011. This is the fee collection address and does not represent the actual operator.

## Investigating Sequencer Centralization

### Public Mainnet RPC Server

```
(.venv) admin@Soneians:~$ cat sequencer_distribution_check.py 
import requests

RPC="https://rpc.soneium.org"
START=0xA3000   # Arbitrary starting block
END=0xA3100     # Arbitrary ending block

counts = {}
for num in range(START, END+1):
    hexnum = hex(num)
    payload = {"jsonrpc":"2.0","id":1,"method":"eth_getBlockByNumber","params":[hexnum, False]}
    r = requests.post(RPC, json=payload).json()
    miner = r["result"]["miner"]
    counts[miner] = counts.get(miner,0)+1

print(counts)
(.venv) admin@Soneians:~$ python sequencer_distribution_check.py
{'0x4200000000000000000000000000000000000011': 257}
```

### Public Minato RPC Server

```
(.venv) admin@Soneians:~$ cat sequencer_distribution_check.py 
import requests

RPC="https://rpc.minato.soneium.org"
START=0xA3000   # Arbitrary starting block
END=0xA3100     # Arbitrary ending block

counts = {}
for num in range(START, END+1):
    hexnum = hex(num)
    payload = {"jsonrpc":"2.0","id":1,"method":"eth_getBlockByNumber","params":[hexnum, False]}
    r = requests.post(RPC, json=payload).json()
    miner = r["result"]["miner"]
    counts[miner] = counts.get(miner,0)+1

print(counts)
(.venv) admin@Soneians:~$ python sequencer_distribution_check.py
{'0x4200000000000000000000000000000000000011': 257}
```

### Summary

 * Currently, both mainnet and minato appear to have only one sequencer.
 * The sequencer fees earned on Soneium Mainnet can be viewed by checking the contract at [0x4200000000000000000000000000000000000011](https://soneium.blockscout.com/address/0x4200000000000000000000000000000000000011).

## Checking L1 ProxyAdmin Owner

### Mainnet

```
(.venv) admin@Soneians:~$ curl -s -X POST https://ethereum.publicnode.com \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"eth_call",
    "params":[
      {"to":"0x89889b569c3a505f3640ee1bd0ac1d557f436d2a","data":"0x8da5cb5b"},
      "latest"
    ]
  }'
{"jsonrpc":"2.0","id":1,"result":"0x0000000000000000000000005a0aae59d09fccbddb6c6cceb07b7279367c3d2a"}
# The last 20 bytes of the 32-byte result is the owner address
```

### Minato

```
(.venv) admin@Soneians:~$ curl -s -X POST https://ethereum-sepolia.publicnode.com \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "id":1,
    "method":"eth_call",
    "params":[
      {"to":"0x4Ca9608Fef202216bc21D543798ec854539bAAd3","data":"0x8da5cb5b"},
      "latest"
    ]
  }'
{"jsonrpc":"2.0","id":1,"result":"0x000000000000000000000000b278818732e5bebb742dc4aa0617ccd1dec76b65"}
# The last 20 bytes of the 32-byte result is the owner address
```

## Checking L2 ProxyAdmin Owner

### Mainnet

```
(.venv) admin@Soneians:~$ curl -s -X POST https://rpc.soneium.org  \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"eth_call",
    "params":[
      {"to":"0x4200000000000000000000000000000000000018","data":"0x8da5cb5b"},
      "latest"
    ]
  }'
{"jsonrpc":"2.0","id":1,"result":"0x0000000000000000000000006b1bae59d09fccbddb6c6cceb07b7279367c4e3b"}
# The last 20 bytes of the 32-byte result is the owner address
```

### Minato

```
(.venv) admin@Soneians:~$ curl -s -X POST https://rpc.minato.soneium.org  \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"eth_call",
    "params":[
      {"to":"0x4200000000000000000000000000000000000018","data":"0x8da5cb5b"},
      "latest"
    ]
  }'
{"jsonrpc":"2.0","id":1,"result":"0x0000000000000000000000002fc3ffc903729a0f03966b917003800b145f67f3"}
# The last 20 bytes of the 32-byte result is the owner address
```

## Checking SystemConfig Contract

### Mainnet

```
(.venv) admin@Soneians:~$ cast call 0x7a8ed66b319911a0f3e7288bddab30d9c0c875c3 "owner()(address)" --rpc-url https://ethereum.publicnode.com
0x509182eC226b3B71D36A3255A80EF0b1A9D43033
(.venv) admin@Soneians:~$ cast call 0x7a8ed66b319911a0f3e7288bddab30d9c0c875c3 "batcherHash()(bytes32)" --rpc-url https://ethereum.publicnode.com
0x0000000000000000000000006776be80dbada6a02b5f2095cf13734ac303b8d1
```

### Minato

```
(.venv) admin@Soneians:~$ cast call 0x4Ca9608Fef202216bc21D543798ec854539bAAd3 "owner()(address)" --rpc-url https://ethereum-sepolia.publicnode.com
0xB278818732E5BEbb742dc4Aa0617ccd1Dec76b65
(.venv) admin@Soneians:~$ cast call 0x4Ca9608Fef202216bc21D543798ec854539bAAd3 "batcherHash()(bytes32)" --rpc-url https://ethereum-sepolia.publicnode.com
0x000000000000000000000000f0ab0441c8f4b89b561ae685b98c6ad5175e0cab
```

## Checking if it's a Gnosis Safe (Multi-sig)

### Mainnet

```
(.venv) admin@Soneians:~$ cast call 0x509182eC226b3B71D36A3255A80EF0b1A9D43033 "getOwners()(address[])" --rpc-url https://ethereum.publicnode.com
[0xd45F9F3990C48AfA5C90404c7a748b4c23FB2cba, 0x94e9Ef16A9eF6C37164A7BCA6CFb03b52d23AF7E, 0x420537Ec5e82CDE86f04F3d61F3aD56F7c7dD32B, 0xb9269f274E7Edc73bf3d923E347d0784e4a5e452, 0xD6db4b8aD9b8BD4665B968fab017ffEAb546F94a, 0xba1a565d2bF6D27F451a459308f423219478c5cB]
(.venv) admin@Soneians:~$ cast call 0x509182eC226b3B71D36A3255A80EF0b1A9D43033 "getThreshold()(uint256)" --rpc-url https://ethereum.publicnode.com
3
```

### Minato

```
(.venv) admin@Soneians:~$ cast call 0xB278818732E5BEbb742dc4Aa0617ccd1Dec76b65 "getOwners()(address[])" --rpc-url https://ethereum-sepolia.publicnode.com
[0x48FF760E582c3740336656349684b4FD4c6ED88F, 0x2b3Aa0Dc0622eFb9426F5A44015aE9151Bd8224C, 0xEc33045FA66cF43E9b5b9F332dc124dbc71c0917, 0x83cC8195856b0463dEd5f052021009b7985FDa2C, 0x127Bae6Fc751dC92111a359500ae91EB437f3dCb]
(.venv) admin@Soneians:~$ cast call 0xB278818732E5BEbb742dc4Aa0617ccd1Dec76b65 "getThreshold()(uint256)" --rpc-url https://ethereum-sepolia.publicnode.com
2
```

### Summary

 * Mainnet has 6 administrators requiring 3 signatures
 * Minato has 5 administrators requiring 2 signatures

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
