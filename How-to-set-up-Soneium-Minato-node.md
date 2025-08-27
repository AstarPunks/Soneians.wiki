# Build an EC2 instance on AWS

 * I am paying my respect to Rahul, the Soneians Guardian, by setting my region to Mumbai, India. ヽ(´ー`)ノ

<img width="150" height="40" alt="image" src="https://github.com/user-attachments/assets/3277361c-c6c1-4fe2-aa81-f02949eef132" />

 * I always choose Debian as my Linux distribution.

<img width="1088" height="691" alt="image" src="https://github.com/user-attachments/assets/5b45c3f1-78e3-4651-856d-9099f23be961" />

 * The [official documentation](https://docs.soneium.org/docs/builders/node) recommends i3.2xlarge (8 vCPUs, 61GB RAM, with NVMe), but this costs around \$600 per month and I believe it’s overkill for personal testing purposes. Therefore, I chose m6i.xlarge (4 vCPUs, 16GB RAM), prioritizing cost performance.　With this configuration, the monthly fee is about \$150 for the instance usage and \$100 for the storage usage, for a total of around \$250.
I also think it’s possible to lower the specs even further.

 
<img width="1098" height="209" alt="image" src="https://github.com/user-attachments/assets/d6eb9a7e-d486-45c3-b1ac-74102f2838e3" />

 * Create a key pair and leave the network settings as default.

<img width="1095" height="828" alt="image" src="https://github.com/user-attachments/assets/6c75f8ec-5e2f-4da1-a114-443216e8ed77" />

 * I will prepare a 1300GB disk size this time.

<img width="1089" height="467" alt="image" src="https://github.com/user-attachments/assets/4ffff1b3-5230-4b44-8eb2-72b1ced7dd2b" />

 * If you can connect to the instance you built via SSH, the EC2 instance setup is complete!

```
$ ssh admin@3.109.4.176 -i keys/Soneians.pem
Linux ip-172-31-44-38 6.1.0-32-cloud-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.1.129-1 (2025-03-06) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
admin@ip-172-31-44-38:~$ 
```

# Installing Docker and Docker Compose

According to the official documentation, instructions for building a Minato node using binaries are expected to be released soon, but as of 2025/08/18 only the installation method using Docker and Docker Compose is provided, so we will follow that method.

## Installing Docker

```
# 1. Update package information
$ sudo apt-get update

# 2. Install required packages
$ sudo apt-get install -y ca-certificates curl gnupg

# 3. Create directory for Docker GPG key
$ sudo install -m 0755 -d /etc/apt/keyrings

# 4. Obtain Docker GPG key
$ curl -fsSL https://download.docker.com/linux/debian/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null

# 5. Assign appropriate permissions to the GPG key
$ sudo chmod a+r /etc/apt/keyrings/docker.asc

# 6. Add Docker repository (corrected for Debian, not Ubuntu)
$ echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 7. Update package information
$ sudo apt-get update

# 8. Install Docker-related packages
$ sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 9. Check the Docker version
$ docker -v
Docker version 28.3.3, build 980b856
```

## Installing Docker-compose

```
$ sudo apt-get install docker-compose-plugin
$ docker compose version
Docker Compose version v2.39.1
```

# Build a Soneium Minato node

## Create a directory for running the node

```
admin@Soneians:~$ mkdir soneium-minato-node
admin@Soneians:~$ cd soneium-minato-node
admin@Soneians:~/soneium-minato-node$
```

## Download `docker-compose.yml` and `sample.env`

```
admin@Soneians:~/soneium-minato-node$ wget -O docker-compose.yml https://docs.soneium.org/assets/files/docker-compose-3cd654a677c48caa09b0b8653ca79caa.yml
admin@Soneians:~/soneium-minato-node$ wget -O sample.env https://docs.soneium.org/assets/files/sample-0ac787f5c17af338b0391bc8a81e585e.env
```

## Create `jwt.txt`

```
admin@Soneians:~/soneium-minato-node$ openssl rand -hex 32 > jwt.txt
```

## Create a `.env` file

I copied `sample.env` as `.env` and rewrote the following three items.

 * L1_URL
 * L1_BEACON
 * P2P_ADVERTISE_IP

```
admin@Soneians:~/soneium-minato-node$ cp sample.env .env
(Editting)
admin@Soneians:~/soneium-minato-node$ diff -ur sample.env .env
--- sample.env  2025-08-06 09:23:47.000000000 +0000
+++ .env        2025-08-18 16:10:49.082893179 +0000
@@ -1,5 +1,5 @@
-L1_URL=https://sepolia-l1.url
-L1_BEACON=https://sepolia-beacon-l1.url
+L1_URL=https://ethereum-sepolia-rpc.publicnode.com
+L1_BEACON=https://sepolia.beaconstate.info
 L2_URL=http://op-geth-minato:8551
 RPC_ADDR=127.0.0.1
 RPC_PORT=9545
@@ -11,7 +11,7 @@
 P2P_PRIV_PATH=/data/optimism/p2p.key
 P2P_DISCOVERY_PATH=/data/optimism/p2p.db
 P2P_PEERSTORE_PATH=/data/optimism/p2p-peerstore.db
-P2P_ADVERTISE_IP=<Node Public IP>
+P2P_ADVERTISE_IP=3.109.4.176
 OP_NODE_P2P_PEER_BANNING=false
 METRICS_ENABLED=true
-METRICS_PORT=7310
\ No newline at end of file
+METRICS_PORT=7310
```

## Start the Minato node

```
admin@Soneians:~/soneium-minato-node$ sudo docker compose up -d
admin@Soneians:~/soneium-minato-node$ sudo docker ps
CONTAINER ID   IMAGE                                                                 COMMAND                  CREATED          STATUS          PORTS                                                                                                                                                                                                                   NAMES
0cefc2e1d548   us-docker.pkg.dev/oplabs-tools-artifacts/images/op-node:v1.13.3       "op-node --l1=https:…"   37 seconds ago   Up 37 seconds   0.0.0.0:7310->7310/tcp, [::]:7310->7310/tcp, 0.0.0.0:9222->9222/tcp, [::]:9222->9222/tcp, 0.0.0.0:9545->9545/tcp, [::]:9545->9545/tcp                                                                                   soneium-minato-node-op-node-minato-1
aff7f23119ef   us-docker.pkg.dev/oplabs-tools-artifacts/images/op-geth:v1.101511.0   "geth --datadir=/dat…"   37 seconds ago   Up 37 seconds   0.0.0.0:6060->6060/tcp, [::]:6060->6060/tcp, 0.0.0.0:8545-8546->8545-8546/tcp, [::]:8545-8546->8545-8546/tcp, 0.0.0.0:8551->8551/tcp, [::]:8551->8551/tcp, 0.0.0.0:30303->30303/tcp, [::]:30303->30303/tcp, 30303/udp   soneium-minato-node-op-geth-minato-1
```

# Create a simple script to check the node synchronization status

## Check the status script


```
admin@Soneians:~/soneium-minato-node$ cat minato-status.bash 
#!/usr/bin/env bash
set -euo pipefail

# ====== Settings (change if needed) ======
HOST="127.0.0.1"
EL_HTTP_PORT="8545"   # op-geth HTTP JSON-RPC
EL_WS_PORT="8546"     # op-geth WebSocket (unused but shown)
ENGINE_PORT="8551"    # Engine API (internal)
ON_HTTP_PORT="9545"   # op-node RPC
ON_METRICS_PORT="7310"
EL_METRICS_PORT="6060"
ON_HEALTH_PORT="9222"

CURL="sudo curl -s --max-time 5"
JQ="jq -r"    # required: sudo apt-get install -y jq

divider() { printf "\n========== %s ==========\n" "$1"; }

# Hex → Decimal (64bit assumed)
h2d() {
  local hex="${1#0x}"
  if [[ -z "$hex" ]]; then echo "0"; return; fi
  printf "%d\n" $((16#$hex)) 2>/dev/null || echo "$1"
}

http_status() {
  local url="$1"
  sudo curl -s -o /dev/null -w "%{http_code}" --max-time 5 "$url" || echo "000"
}

jsonrpc() {
  local port="$1"
  local method="$2"
  local params="${3:-[]}"
  $CURL -H "Content-Type: application/json" \
    -d "{\"jsonrpc\":\"2.0\",\"method\":\"$method\",\"params\":$params,\"id\":1}" \
    "http://${HOST}:${port}"
}

# ====== Information retrieval ======

printf "Soneium Minato status @ %s\n" "$(date -u +"%Y-%m-%dT%H:%M:%SZ")"

divider "Basic Info (ChainID / BlockNumber / PeerCount)"
CHAIN_HEX=$(jsonrpc "$EL_HTTP_PORT" "eth_chainId" "[]" | $JQ .result)
BN_HEX=$(jsonrpc "$EL_HTTP_PORT" "eth_blockNumber" "[]" | $JQ .result)
PEERS_HEX=$(jsonrpc "$EL_HTTP_PORT" "net_peerCount" "[]" | $JQ .result)

printf "Chain ID        : %s (dec %s)\n" "$CHAIN_HEX" "$(h2d "$CHAIN_HEX")"
printf "Block Number    : %s (dec %s)\n" "$BN_HEX" "$(h2d "$BN_HEX")"
printf "Peer Count(EL)  : %s (dec %s)\n" "$PEERS_HEX" "$(h2d "$PEERS_HEX")"

divider "Sync status (Execution Layer: eth_syncing)"
SYNC=$(jsonrpc "$EL_HTTP_PORT" "eth_syncing" "[]" | $JQ .result)
if [[ "$SYNC" == "false" ]]; then
  echo "eth_syncing     : false (fully synced)"
else
  # Print key fields (hex)
  jsonrpc "$EL_HTTP_PORT" "eth_syncing" "[]" | $JQ '
    .result
    | {
        startingBlock, currentBlock, highestBlock,
        txIndexFinishedBlocks, txIndexRemainingBlocks
      }'

  # Calculate percentage
  SB=$(echo "$SYNC" | $JQ -r .startingBlock 2>/dev/null || echo "0x0")
  CB=$(echo "$SYNC" | $JQ -r .currentBlock  2>/dev/null || echo "0x0")
  HB=$(echo "$SYNC" | $JQ -r .highestBlock  2>/dev/null || echo "0x0")

  SB_DEC=$(h2d "$SB")
  CB_DEC=$(h2d "$CB")
  HB_DEC=$(h2d "$HB")

  printf "start/current/highest (dec): %s / %s / %s\n" "$SB_DEC" "$CB_DEC" "$HB_DEC"

  if [[ "$HB_DEC" -gt 0 ]]; then
    PERCENT=$(( CB_DEC * 100 / HB_DEC ))
    printf "Sync progress   : %d%%\n" "$PERCENT"
  else
    echo "Sync progress   : (unknown)"
  fi
fi

divider "Latest block summary (EL: eth_getBlockByNumber latest)"
jsonrpc "$EL_HTTP_PORT" "eth_getBlockByNumber" '["latest", false]' | $JQ '.result | {number, hash, timestamp, gasUsed, gasLimit, baseFeePerGas}'

divider "Rollup node sync status (op-node: rollup_syncing)"
ROLLUP=$(jsonrpc "$ON_HTTP_PORT" "rollup_syncing" "[]" | $JQ -r '.result // empty')
if [[ -z "$ROLLUP" ]]; then
  echo "rollup_syncing  : (no data or not supported)"
else
  jsonrpc "$ON_HTTP_PORT" "rollup_syncing" "[]" | $JQ .
fi

divider "Healthcheck / Metrics HTTP Status"
printf "op-node healthz : %s (GET http://%s:%s/healthz)\n" "$(http_status "http://${HOST}:${ON_HEALTH_PORT}/healthz")" "$HOST" "$ON_HEALTH_PORT"
printf "op-node metrics : %s (GET http://%s:%s/metrics)\n" "$(http_status "http://${HOST}:${ON_METRICS_PORT}/metrics")" "$HOST" "$ON_METRICS_PORT"
printf "op-geth metrics : %s (GET http://%s:%s/metrics)\n" "$(http_status "http://${HOST}:${EL_METRICS_PORT}/metrics")" "$HOST" "$EL_METRICS_PORT"

divider "Docker Compose status (reference)"
if command -v sudo >/dev/null && sudo docker compose ps >/dev/null 2>&1; then
  sudo docker compose ps
else
  echo "docker compose not installed or insufficient permissions, skipped."
fi

divider "Local endpoints"
printf "EL RPC (HTTP)   : http://%s:%s\n" "$HOST" "$EL_HTTP_PORT"
printf "EL RPC (WS)     : ws://%s:%s\n"   "$HOST" "$EL_WS_PORT"
printf "Engine API      : http://%s:%s\n" "$HOST" "$ENGINE_PORT"
printf "op-node RPC     : http://%s:%s\n" "$HOST" "$ON_HTTP_PORT"
printf "op-node health  : http://%s:%s/healthz\n" "$HOST" "$ON_HEALTH_PORT"
printf "metrics(op-node): http://%s:%s/metrics\n" "$HOST" "$ON_METRICS_PORT"
printf "metrics(op-geth): http://%s:%s/metrics\n" "$HOST" "$EL_METRICS_PORT"

echo
```

## Execute the status script

```
admin@Soneians:~/soneium-minato-node$ bash minato-status.bash
Soneium Minato status @ 2025-08-19T13:13:03Z

========== Basic Info (ChainID / BlockNumber / PeerCount) ==========
Chain ID        : 0x79a (dec 1946)
Block Number    : 0x1f7e4e (dec 2063950)
Peer Count(EL)  : 0x3 (dec 3)

========== Sync status (Execution Layer: eth_syncing) ==========
{
  "startingBlock": "0x0",
  "currentBlock": "0x1f7e59",
  "highestBlock": "0xf72e17",
  "txIndexFinishedBlocks": "0x1f79ad",
  "txIndexRemainingBlocks": "0x0"
}
start/current/highest (dec): 0 / 2063957 / 16199191
Sync progress   : 12%

========== Latest block summary (EL: eth_getBlockByNumber latest) ==========
{
  "number": "0x1f7e68",
  "hash": "0xe920bf85e2aa026c0c3f0ba8e56ec1de54870b0ea29c2b944512763d7067d061",
  "timestamp": "0x66f4d8b0",
  "gasUsed": "0x298c3",
  "gasLimit": "0x1c9c380",
  "baseFeePerGas": "0xfc"
}

========== Rollup node sync status (op-node: rollup_syncing) ==========
```

 * The status after synchronization.

```
admin@Soneians:~/soneium-minato-node$ bash minato-status.bash 
Soneium Minato status @ 2025-08-24T13:58:45Z

========== Basic Info (ChainID / BlockNumber / PeerCount) ==========
Chain ID        : 0x79a (dec 1946)
Block Number    : 0xfa9f5a (dec 16424794)
Peer Count(EL)  : 0x3 (dec 3)

========== Sync status (Execution Layer: eth_syncing) ==========
eth_syncing     : false (fully synced)

========== Latest block summary (EL: eth_getBlockByNumber latest) ==========
{
  "number": "0xfa9f5a",
  "hash": "0x0894562bc3bcc2311979e65c946ba77261d58d8e162c16c34d9f978b3a610511",
  "timestamp": "0x68ab1a94",
  "gasUsed": "0xb440",
  "gasLimit": "0x2625a00",
  "baseFeePerGas": "0xfc"
}

========== Rollup node sync status (op-node: rollup_syncing) ==========
```

 * As of August 2025, I confirmed that it uses about 950GB of disk space to complete synchronization.

```
admin@Soneians:~$ df -h
Filesystem       Size  Used Avail Use% Mounted on
udev             7.7G     0  7.7G   0% /dev
tmpfs            1.6G  676K  1.6G   1% /run
/dev/nvme0n1p1   1.3T  954G  274G  78% /
tmpfs            7.7G     0  7.7G   0% /dev/shm
tmpfs            5.0M     0  5.0M   0% /run/lock
/dev/nvme0n1p15  124M   12M  113M  10% /boot/efi
tmpfs            1.6G     0  1.6G   0% /run/user/1000
```

# Measuring performance while the node is running

<img width="1121" height="712" alt="image" src="https://github.com/user-attachments/assets/6556c02d-f39c-443e-ba7c-3ab891fd6e90" />

# Relationship Between `op-node` and `op-geth`

## Overview

In the Optimism/Soneium architecture, the **Layer 2 node stack** is split into two major components:

* **`op-node`** → The *rollup node* responsible for deriving the L2 chain from L1 and coordinating consensus.
* **`op-geth`** → The *execution client* responsible for maintaining state, executing transactions, and exposing user-facing JSON-RPC.

Together, they form the backbone of an Optimistic Rollup node.

## 1. `op-node` (Rollup Node / Consensus & Derivation Logic)

* **Responsibilities**

  * Connects to the **Layer 1 (Ethereum/Sepolia)** node via RPC.
  * Reads calldata / rollup batches posted on L1.
  * Derives the canonical **Layer 2 chain** from L1 data.
  * Verifies Sequencer batches and manages fork choice (safe head, finalized head).
  * Communicates with `op-geth` via the **Engine API** (JWT-authenticated).

* **Exposed Ports**

  * `9545` → JSON-RPC for rollup node status / control.
  * `7310` → Prometheus metrics.
  * `9222` → pprof/debug (Go profiler).

## 2. `op-geth` (Execution Client / EVM)

* **Responsibilities**

  * Provides the **EVM execution environment** for Layer 2.
  * Maintains the L2 state and database (via `--datadir`).
  * Executes transactions when instructed by `op-node`.
  * Exposes **user-facing RPC endpoints** for wallets, dApps, and explorers.

* **Exposed Ports**

  * `8545` → HTTP JSON-RPC (e.g., `eth_call`, `eth_chainId`).
  * `8546` → WebSocket JSON-RPC.
  * `8551` → **Engine API (authrpc)** — used *only* by `op-node`. Should never be publicly exposed.
  * `6060` → Prometheus metrics.
  * `30303/tcp,udp` → P2P devp2p networking.

## 3. Communication Flow

```mermaid
flowchart LR
    L1["Ethereum / Sepolia (L1)"] --> OPNode["op-node (Rollup Node)"]
    OPNode -->|"Engine API (JWT over 8551)"| OPGeth["op-geth (Execution Client)"]
    Users["Users / dApps / Wallets"] -->|"eth_* JSON-RPC (8545/8546)"| OPGeth

```

* **op-node**

  * Pulls data from L1.
  * Determines what the L2 chain should look like.
  * Pushes execution instructions to op-geth.

* **op-geth**

  * Executes transactions.
  * Stores and serves chain state.
  * Provides RPC interface for external clients.

## 4. Security & Best Practices

* **Never expose port 8551 (Engine API)** — it is intended only for local op-node ↔ op-geth communication.
* **Restrict 8545/8546 (JSON-RPC)** if exposed to the internet — use IP allowlists, reverse proxies, or rate limiting.
* **Metrics (6060, 7310) and profiling (9222)** should remain internal only.


## 5. In Summary

* **op-node** = the **brains** of the rollup → derives and validates the L2 chain from L1.
* **op-geth** = the **execution engine** → applies transactions, maintains state, and serves RPC.

They form a **two-layer architecture**:

* **Consensus/Derivation** (op-node)
* **Execution** (op-geth)

# Soneium Minato Node – Ports Overview

| Port              | Process / Service                    | Purpose                                              | Exposure Recommendation                                                                                   |
| ----------------- | ------------------------------------ | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **8545/tcp**      | op-geth (Execution Layer RPC / HTTP) | Ethereum JSON-RPC API (used by apps, dApps, clients) | **Keep private** (if shared, restrict via VPN/Auth)                                                       |
| **8546/tcp**      | op-geth (Execution Layer WebSocket)  | WebSocket RPC API                                    | **Keep private** (disable if not needed)                                                                  |
| **8551/tcp**      | op-geth (Engine API)                 | Execution ↔ Consensus (communication with op-node)   | **Local only** (no need to expose)                                                                        |
| **30303/tcp,udp** | op-geth (P2P)                        | Ethereum P2P network (block & tx propagation)        | **Expose if contributing to network**. For dev-only use, can keep closed (sync may be slower/less stable) |
| **9222/tcp**      | op-node                              | op-node management / healthz endpoint                | **Private only** (internal monitoring)                                                                    |
| **9545/tcp**      | op-node (Rollup Node RPC)            | L2 RPC (e.g. rollup\_syncing, OP-stack APIs)         | **Keep private** (open only within VPN/Auth)                                                              |
| **6060/tcp**      | op-geth (metrics)                    | op-geth metrics endpoint                             | **Private monitoring only**                                                                               |
| **7310/tcp**      | op-node (metrics)                    | op-node metrics endpoint                             | **Private monitoring only**                                                                               |



# CheatSheets

## Verify that the jwt.txt of the host, op-node, and geth-node match

```
sha256sum jwt.txt
sudo docker exec -it soneium-minato-node-op-geth-minato-1 cat /etc/optimism/jwt.txt | sha256sum
sudo docker exec -it soneium-minato-node-op-node-minato-1 cat /etc/optimism/jwt.txt | sha256sum
```

## Check geth-node logs

```
sudo ocker logs -f soneium-minato-node-op-geth-minato-1
sudo docker logs soneium-minato-node-op-geth-minato-1 --tail 50
```

## Check op-node logs

```
sudo docker logs -f soneium-minato-node-op-node-minato-1
sudo docker logs soneium-minato-node-op-node-minato-1 --tail 50
```

# References

 * https://docs.soneium.org/docs/builders/node
 * https://docs.soneium.org/docs/builders/faq
 * https://docs.optimism.io/operators/node-operators/tutorials/run-node-from-source#hardware-requirements
 * https://ethereum.org/en/developers/docs/nodes-and-clients/run-a-node/

