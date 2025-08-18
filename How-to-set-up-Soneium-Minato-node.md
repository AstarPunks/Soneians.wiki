# Build an EC2 instance on AWS

 * I am paying my respect to Rahul, the Soneians Guardian, by setting my region to Mumbai, India. ヽ(´ー`)ノ

<img width="209" height="45" alt="image" src="https://github.com/user-attachments/assets/07d4b81b-913a-400b-ba31-b87f785ce7bc" />

 * I always choose Debian as my Linux distribution.

<img width="1089" height="708" alt="image" src="https://github.com/user-attachments/assets/6a11b19e-ed2e-4d70-9496-88f6d68d57ea" />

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


# References

 * https://docs.soneium.org/docs/builders/node

