# Overview

1. [Overview](#1Overview)
2. [Hardware Environment](#2hardware-environment)
3. [Account](#3account)  
    3.1 [Create stash account](#31create-stash-account)  
    3.2 [Create controller account](#32create-controller-account)  
    3.3 [Bond](#33bond)  
4. [Software Environment](#4-Software-Environment)  
    4.1 [BIOS settings](#41bios-setting)  
    4.2 [Download Crust node](#42-Download-Crust-node)  
    4.3 [Install dependencies](#43-Install-dependencies)  
5. [Configuration](#5-Configuration)  
    5.1 [Config node settings](#51-Config-node-setting)  
    5.2 [Generate compose file](#52-Generate-compose-file)  
6. [Node Initial Start-up](#6-node-initial-start-up)  
    6.1 [Start Chain](#61-Start-Chain)  
    6.2 [Start API](#62-Start-API)  
    6.3 [Start sWorker](#63-Start-sWorker)  
7. [Join GPoS](#7-Join-GPoS)
8. [Join Storage Market (Optional)](#8-Join-Storage-Market-Optional)  
    8.1 [Fixed public IP (Optional)](#81-Fixed-public-IP-Optional)  
    8.2 [FastDFS setting](#82FastDFS-setting)  
    8.3 [Karst configuration](#83-karst-configuration)  
    8.4 [Start Karst](#84start-karst)  
    8.5 [Pledge, Register, Order](#85-pledge-register-order)  
9. [Node Restart](#9-node-restart)  
    9.1 [Update SGX Driver](#91-update-sgx-driver)  
    9.2 [Stop Crust Related Processes](#92-stop-crust-related-processes)  
    9.3 [Restart Chain Process](#93-restart-chain-process)  
    9.4 [Restart API](#94-restart-api)  
    9.5 [Restart sWorker](#95-restart-sworker)  
    9.6 [Restart Karst](#96-restart-karst)  

## 1. Overview

In this tutorial, we will introduce how to become a validator (verifier) ​​and provider (storage provider) in Crust test network - Maxwell, including the recommendation of hardware devices, operating system settings, application startup processes, and the usage of polkadot.js/apps website. 

## 2. Hardware Environment

> ***Note***: Make sure your CPU supports SGX. Run a [check script](https://github.com/crustio/crust/wiki/Check-TEE-supportive) or search from [Intel Official Website](https://www.intel.com/content/www/us/en/search.html)

|              | Recommended Configuration                                                                                                                                                                                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Node Service | Intel Core i5-9600KF processor (support SGX, check other adequate processor type from intel official );Western Digital 512G SSD(as system disk to store node data);8G RAM or above;Seagate (SEAGATE) Hard Disk 8TB SkyHawk 7200 rpm 256M (as storage disk, storage service data); |
| OS           | Ubuntu 16.04/18.04                                                                                                                                                                                                                                                                                                              |
| Bandwidth    | 100M，stable                                                                                                                                                                                                                                                                                                                    |

## 3. Account

Account is your on-chain identity. As a node, you need an account to bind to the node to obtain block rewards. As a bi-account model (Controller/Stash), Crust requires specific account binding operations in [Crust Apps](http://apps.crust.network/), this section will explain how to create accounts and bind them.

### 3.1 Create stash account

Select "Accounts" in the left navigation bar, then click "Add account".

![add_account](https://uploader.shimo.im/f/fLxaOTV2SqGIWbeS.png!thumbnail)

Enter account name and password, click "Save", the account will be created and backed up on your device.

![create_stash](https://uploader.shimo.im/f/IpyzCgw2NhwIRo1w.png!thumbnail)

We use account (`TESTACCOUNT`) as stash account. The stash account act as user's main account, used to manage the user's token. Some CRUs are required in the account for staking.

### 3.2 Create controller account

Repeat steps above to create another account (Controller account)

![create_controller](https://uploader.shimo.im/f/5zl4bEjo44KnHzUl.png!thumbnail)

The "TEST_CONTROLLER" account act as a "Controller" to manipulate assets. Some CRUs are required in the account to pay transaction fees.

### 3.3 Bond

Click "Staking" in the left navigation bar, click "Account actions".

 ![new_bond](https://uploader.shimo.im/f/IxWw4kEVl5QPxLBG.png!thumbnail)

Click "Bond" in the upper right corner, and select Stash and Controller accounts accordingly in the pop-up page, fill in the amount of Bond value (the amount here represents the amount the Controller account governable), click "Bond".

![add_bond](https://uploader.shimo.im/f/HFGLAZqW9VWPiPcJ.png!thumbnail)

Bond involves on-chain operations, so it is necessary to unlock the *Stash account* and consume the tx fee.

![stash_bond](https://uploader.shimo.im/f/w2unjuv471VpLKkI.png!thumbnail)

After bond operation, you can see that a Bond relationship has been added to the page.

![bond_done](https://uploader.shimo.im/f/TI91I7DTz6kaoAQl.png!thumbnail)

## 4. Software Environment

### 4.1 BIOS setting

SGX module is turned off by default, you need to turn it on in your BIOS. First, set the "BIOS SGX" to enable, and turn off "Secure Boot" (some motherboards do not have this setting, then leave it).

### 4.2 Download Crust node

- Download

```shell
wget https://github.com/crustio/crust-node/archive/v0.5.0.tar.gz
```

- Unzip

```shell
tar -xvf v0.5.0.tar.gz
```

- Enter `crust-node`

```shell
cd crust-node-0.5.0
```

### 4.3 Install dependencies

- Install docker

```shell
curl -fsSL https://get.docker.com | bash -s docker
```

- Install docker-compose

```shell
sudo apt install docker-compose
```

- Install SGX drive

```shell
sudo ./scripts/install_sgx_driver.sh
```

- Download official docker images

```shell
sudo docker pull crustio/config-generator:0.1.0
sudo docker pull crustio/crust:0.7.0
sudo docker pull crustio/crust-api:0.5.0
sudo docker pull crustio/crust-sworker:0.5.0
sudo docker pull crustio/karst:0.2.0
```

## 5. Configuration

### 5.1 Config node setting

1. Edit config

```shell
vi config.yaml
```

2. Change the value of "backup" and "password" in `config.yaml`

> **backup** is the backup file for account，while **password** is account password.

![identity_config](https://uploader.shimo.im/f/ET5pTusm8PLJxkiY.png!thumbnail)

3. Modify the path and capacity of SRD (Sealed Random Data)

> Here is a brief introduction to SRD. The program temporarily fills the hard disk space under srd_paths through a random algorithm inside SGX, then this space can be detected by TEE, and it's storage status can be reported to Crust Network as reserved space.

The SRD path format is as following (it must be an absolute path)

![srd_config](https://uploader.shimo.im/f/ufbjQ8UexUvybDBw.png!thumbnail)

The config reprensents:

- `srd_paths`: sWorker will do SRD in the two directories - `/harddisk1` and `/harddisk2` (make sure you already mount the disks and fill in the right paths).
- `srd_init_capacity`: capacity which sWorker will do SRD, unit is `GB`.

### 5.2 Generate compose file

Run the generated configuration script

```shell
sudo ./scripts/gen_config.sh
```

You will see following logs once the script run to completed.

![compose_config](https://uploader.shimo.im/f/E06xL1x6H7iCNF7B.png!thumbnail)

## 6. Node Initial Start-up

### 6.1 Start Chain

- Go to build directory

```shell
cd build
```

- Start

```shell
sudo docker-compose up -d crust
```

- Check logs

```shell
sudo docker logs crust-0.7.0 -f
```

You will see following logs once the block syncing process completed

![start chain](https://uploader.shimo.im/f/WPS4Y5gYP4Ttmb0g.png!thumbnail)

- Open port:

```shell
sudo ufw allow 30333
```

***Make sure the block syncing process completed, then get session key***

- Get session key

```shell
curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_rotateKeys", "params":[]}' http://localhost:9933 
```

Copy the session key which marked as following:

![session_key](https://uploader.shimo.im/f/bJTpPCS9jH0w3N4Z.png!thumbnail)

- Set session key

Go to [Crust Apps](http://apps.crust.network), fill the session key into the "Keys" blank of `extrinsics/session/setKeys` page (by your controller account):

![set_session_key](https://uploader.shimo.im/f/blsK6LkrlIt0pr5G.png!thumbnail)

### 6.2 Start API

> ***Note***: Make sure the block syncing process completed, run the command:

- Start API

```shell
sudo docker-compose up -d crust-api
```

- Query: query the block height to test API installation

```shell
curl 'http://127.0.0.1:56666/api/v1/block/header'
```

Following result means startup successful:

![crust-api-success](https://uploader.shimo.im/f/xItUHRFp1hvZyvJZ.png!thumbnail)

### 6.3 Start sWorker

- Start sWorker

```shell
sudo docker-compose up -d crust-sworker
```

- Query sWorker status

```shell
sudo docker logs crust-sworker-0.5.0 -f
```

Work Report upload success shows below:

![sworker_success](https://uploader.shimo.im/f/gNOSw4teo2tmXJv4.png!thumbnail)

## 7. Join GPoS

Wait for 2 ERA cycles after the first Work Report uploaded. Go to "Chain state" -> "Storage" page in [Crust Apps](http://apps.crust.network), set "selected state query" to "staking", set the blank in the right as "Stake Limit", input your Stash account into the "AccountId" blank, then click "+" button, you can check your stake limit for your stash account.

![stake_limit](https://uploader.shimo.im/f/yt9qutgKVruL1kX4.png!thumbnail)

If the result is not 0, **congratulations** 🎉! Now you are able to execute following validate process.

![validate](https://uploader.shimo.im/f/GifgJLG72H1w2sOk.png!thumbnail)

In the next era, you will becoming a validator or candidate(in the waiting list):

![validate_success](https://uploader.shimo.im/f/q2lzskLLTCic5B0u.png!thumbnail)

## 8. Join Storage Market (Optional)

### 8.1 Fixed public IP (Optional)

If you want to provide public storage service to get storage orders from Crust network, a public IP address is recommended. If you do not have a public IP address, you can use [frp](https://github.com/fatedier/frp) to throught your network.

### 8.2 FastDFS setting

Make sure that FastDFS has been started locally. Note that the storage path of FastDFS must same as the SRD path configured in sWorker. Please clone the [repo](https://github.com/LowEntropyBody/docker-fastdfs-with-nginx) and refer the [README](https://github.com/LowEntropyBody/docker-fastdfs-with-nginx/blob/master/README.md) to install FastDFS. Assume that the configured FastDFS tracker port is 22122, storage port is 23000 and nginx port is 8888. Execute port opening command

```shell
sudo ufw allow 22122
sudo ufw allow 23000
sudo ufw allow 8888
```

### 8.3 Karst configuration

- Back to `crust-node-0.5.0` dirctory
- Open config file:

```shell
vi config.yaml
```

- Edit `tracker_addrs`

![tracker_config](https://uploader.shimo.im/f/poWnFzTXOIGkkqH5.png!thumbnail)

- Run the config file again:

```shell
sudo ./scripts/gen_config.sh
```

- Follow logs shows config success:

![karst_success](https://uploader.shimo.im/f/ioarz9UdLpEpEdBF.png!thumbnail)

### 8.4 Start Karst

- Go to build again:

```shell
cd build
```

- Start karst

```shell
sudo docker-compose up -d karst
```

### 8.5 Pledge, Register, Order

#### Pledge

In [Crust Apps](http://apps.crust.network), go to "Extrinsics" page, select your Controller account in "using the selected account", set "submit the following extrinsic" as "market", set right blank as "pledge", set "value" as the CRU amount you would like to stake to yourself, then click "Submit Transaction".

![pledge](https://uploader.shimo.im/f/IkGpGuUor7G2QPGv.png!thumbnail)

#### Register

> **Note**: Before you register, **make sure**:  
> 1.Your account have work report reported  
> 2.Controller account has deposit already  

- Register with karst

```shell
sudo docker exec -it karst-0.2.0 /bin/bash -c 'karst register ws://162.168.50.7:17000 100'
```

- Params
  - `ws://162.168.50.7:17000`: Exposed websocket address of Karst;
  - `100`: Storage price which unit is pico (1 CRU = 10^12 pico), which means the storage price of store 1MB file for 1 minute, you can decide the price for your owner storage, the minimum value is 40 pico;

- Open port and get ready to take your orders

    ```shell
    sudo ufw allow 17000
    ```

## 9. Node Restart
If you need to restart your host machine or Crust node process for any reason, please refer to the following steps. 
Please note: This section only includes the startup steps of Crust node programs. Hardware/Software system settings and checks such as disk mounting, frp NAT penetration and FastDFS installation are not included. Please make sure your system operates normally and execute following steps. We will provide a one-click start program in future version.

### 9.1 Update SGX Driver

Once the machine gets restarted, the system may automatically check and update some of related OS modules. To ensure the normal operation of the node program, please re-execute the following script to keep the SGX driver verison up to date:

```shell
cd crust-node-0.5.0
sudo ./scripts/install_sgx_driver.sh
```

### 9.2 Stop Crust Related Processes

```shell
cd build
sudo docker-compose down
```

### 9.3 Restart Chain Process
After the local chain is disconnected from Crust main network for a period of time, the local chain needs to sync to the latest block. Execute the following command to restart the chain:

```shell
sudo docker-compose up -d crust
```

Query the chain logs based on a container ID:
```shell
sudo docker logs crust-0.7.0 -f
```
The following logs indicate that the chain gets started and synchronized successfully:
![UTOOLS1597232136803.png](https://img01.sogoucdn.com/app/a/100520146/f2db36fa4fcb7644bd4ac0f879814812)

### 9.4 Restart API

Make sure that the chain has synchronized to the latest block height and then perform the following operations (once you got logs output contents like（不是举例，要用like） "Imported #xxxx" and value of "best" reaches the latest block, it indicates that it is synchronized to the latest block), run the command as follows:

```shell
sudo docker-compose up -d crust-api
```

Test the height query API
```shell
curl 'http://127.0.0.1:56666/api/v1/block/header'
```

Following result indicates startup successful:
![UTOOLS1597232160727.png](https://img02.sogoucdn.com/app/a/100520146/3c3e1ce8b9d30a54dfe14248a3879118)

### 9.5 Restart sWorker

The startup command is as follows:

```shell
sudo docker-compose up -d crust-sworker
```

Check sWorker logs:

```shell
sudo docker logs crust-sworker-0.5.0 -f
```

Following result indicates workreport is reported successfullly:
![UTOOLS1597232192341.png](https://img04.sogoucdn.com/app/a/100520146/314effa6bdc630a5d9839a3f5ef93379)

### 9.6 Restart Karst

```shell
sudo docker-compose up -d karst
```