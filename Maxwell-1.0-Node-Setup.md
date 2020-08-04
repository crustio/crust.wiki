# Overview

1. [Overview](#1-Overview)
2. [Hardware Environment](#2-Hardware-Environment)
3. [Account](#3-Account)  
    3.1 [Create stash account](#3.1-Create-stash-account)  
    3.2 [Create controller account](#3.2-Create-controller-account)  
    3.3 [Bond](#3.3-Bond)  
4. [Software Environment](#4-Software-Environment)  
    4.1 [BIOS settings](#4.1-BIOS-setting)  
    4.2 [Download Crust node](#4.2-Download-Crust-node)  
    4.3 [Install dependencies](#4.3-Install-dependencies)  
5. [Configuration](#5-Configuration)  
    5.1 [Config node settings](#5.1-Config-node-setting)  
    5.2 [Generate compose file](#5.2-Generate-compose-file)  
6. [Start Node](#6-Start-Node)  
    6.1 [Start Chain](#6.1-Start-Chain)  
    6.2 [Start API](#6.2-Start-API)  
    6.3 [Start sWorker](#6.3-Start-sWorker)  
7. [Join GPoS](#7-Join-GPoS)
8. [Join Storage Market (Optional)](#8-Join-Storage-Market-(Optional))  
    8.1 [Fixed public IP (Optional)](#8.1-Fixed-public-IP-(Optional))  
    8.2 [FastDFS setting](#8.2-FastDFS-setting)  
    8.3 [Software configuration](#8.3-Software-configuration)  
    8.4 [Start Karst](#8.4-Start-Karst)  
    8.5 [Pledge, Register, Order](#8.5-Pledge,-Register,-Order)  

## 1. Overview

In this tutorial, we will introduce how to become a validator (verifier) ​​and provider (storage provider), including the recommendation of hardware devices, operating system settings, application startup, and the use of polkadot.js/apps website. Make you join the CRUST test network easily.

## 2. Hardware Environment

> ***Note***: Make sure your CPU supports SGX. Run a [checking script](https://github.com/crustio/crust/wiki/Check-TEE-supportive) or search from [Intel Official Website](https://www.intel.com/content/www/us/en/search.html)

|              | Recommended Configuration                                                                                                                                                                                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Node Service | Intel Core i5-9600KF processor (support SGX, check other adequate processor type from intel official );Western Digital 512G solid state disk(as system disk to store node data);8G RAM or above;Hard Disk Seagate (SEAGATE) Surveillance Hard Disk 8TB Cool Eagle Series 7200 rpm 256M (as storage disk, storage service data); |
| OS           | Ubuntu 16.04/18.04                                                                                                                                                                                                                                                                                                              |
| Bandwidth    | 100M，stable                                                                                                                                                                                                                                                                                                                    |

## 3. Account

Account system in Crust, is an on-chain identity system. As a node, you need an account to bind to the node to obtain block rewards. As a bi-account model (Controller/Stash), Crust requires specific account binding operations. By operating [Crust Apps](http://apps.crust.network/), this section will explain how to create an account and bind the account relationship.

### 3.1 Create stash account

Select "Accounts" in the left navigation bar, then click "Add account".

![add_account](https://uploader.shimo.im/f/fLxaOTV2SqGIWbeS.png!thumbnail)

Enter the account name and the password, click "Save", the account will be backed up on your device by default.

![create_stash](https://uploader.shimo.im/f/IpyzCgw2NhwIRo1w.png!thumbnail)

We use the first newly created account `TESTACCOUNT` as the Stash account. The Stash account is the user's main account, used to manage the user's token. Some CRUs are required in the account for staking.

### 3.2 Create controller account

Repeat the steps to create another account to create another account.

![create_controller](https://uploader.shimo.im/f/5zl4bEjo44KnHzUl.png!thumbnail)

You can name the new account as "TEST_CONTROLLER" to remind ourselves that this account will be used as a Controller to manipulate assets. Some CRUs are required in the account to pay transaction fees for reporting works.

### 3.3 Bond

Click "Staking" in the left navigation bar, click "Account actions".

 ![new_bond](https://uploader.shimo.im/f/IxWw4kEVl5QPxLBG.png!thumbnail)

Click "Bond" in the upper right corner, and select Stash and Controller accounts accordingly in the pop-up page, fill in the amount of Bond required (the amount here represents the amount allowed to operate on the Controller account), and finally click "Bond".

![add_bond](https://uploader.shimo.im/f/HFGLAZqW9VWPiPcJ.png!thumbnail)

Bond involves operations on the chain, so it is necessary to unlock the *Stash account* and consume the tx fee.

![stash_bond](https://uploader.shimo.im/f/w2unjuv471VpLKkI.png!thumbnail)

After bond operation, you can see that a Bond relationship has been added to the page.

![bond_done](https://uploader.shimo.im/f/TI91I7DTz6kaoAQl.png!thumbnail)

## 4. Software Environment

### 4.1 BIOS setting

Generally speaking, the SGX module of the machine is turned off by default, and we need to change it in the BIOS. First, set the "BIOS SGX" to enable, and turn off "Secure Boot" (some motherboards do not have this setting).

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
sudo docker pull crustio/config-generator:0.1.0 &
sudo docker pull crustio/crust:0.7.0 &
sudo docker pull crustio/crust-api:0.5.0 &
sudo docker pull crustio/crust-sworker:0.5.0 &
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

3. Modify the path and capacity of SRD (Sealed Random Data)–

> Here is a brief introduction to SRD. The program temporarily fills the hard disk space under srd_paths through a random algorithm inside SGX, and then this space can be detected by TEE and the storage status can be reported to Crust Network as reserved space.

The format is as follows (it must be an absolute path)

![srd_config](https://uploader.shimo.im/f/ufbjQ8UexUvybDBw.png!thumbnail)

The config reprensents:

- `srd_paths`: The program will perform SRD operations in the two directories `/harddisk1` and `/harddisk2` (you need to mount directories for certain hard disks), for example, in upper picture means there are two discs mounted to `/harddisk1` and `/harddisk2`
- `srd_init_capacity`: refers to a total of SRD 2000G random files

### 5.2 Generate compose file

Run the generated configuration script

```shell
sudo ./scripts/gen_config.sh
```

You will see following logs once the script completed.

![compose_config](https://uploader.shimo.im/f/E06xL1x6H7iCNF7B.png!thumbnail)

## 6. Start Node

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

The session key is marked as following:

![session_key](https://uploader.shimo.im/f/bJTpPCS9jH0w3N4Z.png!thumbnail)

- Set session key

Go to [Crust Apps](http://apps.crust.network), fill the session key into the "Keys" blank of `extrinsics/session/setKeys` page (by your controller account):

![图片](https://uploader.shimo.im/f/blsK6LkrlIt0pr5G.png!thumbnail)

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

The following result shows successful startup:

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

Follow shows Work Report upload success:

![sworker_success](https://uploader.shimo.im/f/gNOSw4teo2tmXJv4.png!thumbnail)

## 7. Join GPoS

Wait for 2 ERAs after the first Work Report uploaded，in Crust Apps, Go to "Chain state" -> "Storage" page, set "selected state query" to "staking", set the blank in the right as "Stake Limit", input your Stash account into the "AccountId" blank, then click "+" button, you can check your stake limit for your stash account.

![stake_limit](https://uploader.shimo.im/f/yt9qutgKVruL1kX4.png!thumbnail)

If the result is not 0, **congratulations** 🎉! Now you are able to execute following validate process.

![validate](https://uploader.shimo.im/f/GifgJLG72H1w2sOk.png!thumbnail)

In the next era, you will whether be a validator or in the waiting list:

![validate_success](https://uploader.shimo.im/f/q2lzskLLTCic5B0u.png!thumbnail)

## 8. Join Storage Market (Optional)

### 8.1 Fixed public IP (Optional)

If you want to provide public storage service to get more storage orders from internet, fixed public ip is recommended solution. If you do not have fixed public ip, you can use [frp](https://github.com/fatedier/frp) to throught your network.

### 8.2 FastDFS setting

Make sure that FastDFS has been started locally. Note that the storage path of FastDFS storage must correspond to the SRD path configured by sWorker. Please clone the [repo](https://github.com/LowEntropyBody/docker-fastdfs-with-nginx) and refer the [README](https://github.com/LowEntropyBody/docker-fastdfs-with-nginx/blob/master/README.md) to install FastDFS. Assume that the configured FastDFS tracker port is 22122, storage port is 23000 and nginx port is 8888. Execute port opening command

```shell
sudo ufw allow 22122 &
sudo ufw allow 23000 &
sudo ufw allow 8888
```

### 8.3 Software configuration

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

In [Crust Apps](http://apps.crust.network), go to "Extrinsics" page, select your Controller account in "using the selected ac ecount", set "submit the following extrinsic" as "market", set right blank as "pledge", set "value" as the CRUs you would like to stake to yourself, then click "Submit Transaction".

![pledge](https://uploader.shimo.im/f/IkGpGuUor7G2QPGv.png!thumbnail)

#### Register

> **Note**: Before you register, **make sure** you already:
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