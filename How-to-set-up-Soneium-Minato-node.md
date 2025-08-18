# Build an EC2 instance on AWS

 * I am paying my respect to Rahul, the Soneians Guardian, by setting my region to Mumbai, India. ヽ(´ー`)ノ

<img width="150" height="40" alt="image" src="https://github.com/user-attachments/assets/3277361c-c6c1-4fe2-aa81-f02949eef132" />

 * I always choose Debian as my Linux distribution.

<img width="1088" height="691" alt="image" src="https://github.com/user-attachments/assets/5b45c3f1-78e3-4651-856d-9099f23be961" />

 * As for the instance type, I choose **i3.2xlarge**, as recommended in the official documentation.

<img width="1001" height="152" alt="image" src="https://github.com/user-attachments/assets/5eadb946-909b-43fe-8acb-fbd6a7ba73f2" />

<img width="1084" height="212" alt="image" src="https://github.com/user-attachments/assets/b9329d42-9769-4265-a9dd-5df6592068bd" />

 * Create a key pair and leave the network settings as default.

<img width="1091" height="183" alt="image" src="https://github.com/user-attachments/assets/ba53b7d8-4eae-4a4a-a8ef-7483fd6a717d" />

<img width="1084" height="630" alt="image" src="https://github.com/user-attachments/assets/0c6fb6dd-48b3-4358-b900-86ef65b5861a" />

 * I will prepare a 100GB disk size this time.

<img width="1088" height="495" alt="image" src="https://github.com/user-attachments/assets/e69f9643-514a-4e1b-8fc8-a1c18318842a" />

 * Let’s check the information of the EC2 instance that was finally created.

<img width="1395" height="673" alt="image" src="https://github.com/user-attachments/assets/a791dcf8-a5e1-4a32-8252-ecaa9bcc167a" />

 * If you can connect to the instance you built via SSH, the EC2 instance setup is complete!

```
$ ssh admin@15.206.146.171 -i keys/Soneians.pem

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
admin@ip-172-31-44-73:~$
```

 * Let’s also make sure to check the initial installation state!

<img width="1909" height="637" alt="image" src="https://github.com/user-attachments/assets/1c413c38-62ca-4902-a1ea-b4193087466b" />

```
admin@Soneians:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev             30G     0   30G   0% /dev
tmpfs           6.0G  508K  6.0G   1% /run
/dev/xvda1       99G  1.1G   94G   2% /
tmpfs            30G     0   30G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/xvda15     124M   12M  113M  10% /boot/efi
tmpfs           6.0G     0  6.0G   0% /run/user/1000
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

```
admin@Soneians:~/soneium-minato-node$ cp sample.env .env
(editting)
admin@Soneians:~/soneium-minato-node$ diff -ur sample.env .env
--- sample.env  2025-08-06 09:23:47.000000000 +0000
+++ .env        2025-08-18 10:00:44.065039669 +0000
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
+P2P_ADVERTISE_IP=15.206.146.171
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
Soneium Minato status @ 2025-08-18T14:11:22Z

========== Basic Info (ChainID / BlockNumber / PeerCount) ==========
Chain ID        : 0x79a (dec 1946)
Block Number    : 0x1e0e85 (dec 1969797)
Peer Count(EL)  : 0x3 (dec 3)

========== Sync status (Execution Layer: eth_syncing) ==========
{
  "startingBlock": "0x0",
  "currentBlock": "0x1e0e8a",
  "highestBlock": "0xf6ac10",
  "txIndexFinishedBlocks": "0x1e0cb2",
  "txIndexRemainingBlocks": "0x0"
}
start/current/highest (dec): 0 / 1969799 / 16165904
Sync progress   : 12%

========== Latest block summary (EL: eth_getBlockByNumber latest) ==========
{
  "number": "0x1e0e98",
  "hash": "0x44c992ec82575b976b06a022bdc5179edadbbd07d24387ab9120f68f64fb10bb",
  "timestamp": "0x66f1f910",
  "gasUsed": "0x22dbc",
  "gasLimit": "0x1c9c380",
  "baseFeePerGas": "0x100"
}

========== Rollup node sync status (op-node: rollup_syncing) ==========
```

# References

 * https://docs.soneium.org/docs/builders/node

