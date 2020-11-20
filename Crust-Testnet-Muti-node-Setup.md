
# 1. Overview
In this tutorial, we will introduce how you can become a Validator/Candidate or a Merchant to obtain corresponding revenues in Crust network. Specifically, we will cover such aspects as the selection of hardware equipment, operating system settings, as well as the startup and use of related Apps to help you join Crust incentivized testnet. It should be noted that some Linux pre-knowledge is expected of you by this tutorial, and please do follow our guideline steps and do not skip any of them. If you have any questions, please contact the Crust official.

# 2. Hardware requests
In the multi-node mode, your devices will be either service nodes or storage nodes. A 1+N topology structure will be adopted, where a service node corresponds to N storage nodes:
* **Service nodes**: mainly for running chain modules while participating in block production. we strongly recommend that the Kusama network or other projects similar to Polkadot ecology use a fixed public IP for block generation, in case of an unstable block generation that may bring losses. If necessary, this type of nodes can also be configured in a cloud computer.
* **Storage nodes**: mainly for running chain modules (full nodes not participating in block generation) and storage modules. Such nodes need to be in an SGX environment. They can be horizontally expanded. In the incentivized testnet stage, a chain account can support up to 10 storage nodes.

Below is a multi-node topology diagram:
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/multinode.png)

For detailed configuration requirements and recommendations, please refer to the official spec.

# 3. Crust account
   
Check here for how to create [Crust Accout](https://github.com/crustio/crust/wiki/Crust-Account)
 
# 4. Service node configuration and startup
## 4.1 Software requests
## 4.1.1 Download crust-node installation package
a. Download
```shell
wget https://github.com/crustio/crust-node/archive/v0.7.0.tar.gz
```
b. Unzip
```shell
tar -xvf v0.7.0.tar.gz
```
c. Enter the installation directory
```shell
cd crust-node-0.7.0
```

4.1.2 Install Crust service
Please note before installation:
* The program will be installed in the /opt/crust path, please make sure that there is more than 100G of SSD space available in the path
* If you have run Crust incentivized testnet before, please close the program and clear the data before the installation. For details, please refer to section 7.2
* The installation process involves downloading related dependencies and docker images, which may be a little time-consuming and may even fail due to unexpected network problems. If this does occur, please repeat installation actions until it is 100% complete.
  
Installation command:
```shell
sudo ./install.sh --registry cn
```

## 4.2. Node settings
### 4.2.1 Start editing
Execute the following command to edit the node configuration file (for those who are not familiar with vim actions, please refer to this tutorial, or use other linux file editors)
```shell
sudo vim /opt/crust/crust-node/config.yaml
```

### 4.2.2 Configure node running mode
Switch "node.sworker" to "disable"
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/mutinode/4/1.png)

### 4.2.3 Modify node name
Modify the "name" in config.yaml. The "name" represents the name of the Crust chain node, which can be named freely (but with no space):
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/mutinode/4/2.png)

## 4.3 Node startup
### 4.3.1 Preparation
First, please make sure that the following interfaces are not occupied: 30888，19944 and 19933. Then please open the P2P port of the chain. The command is:
```shell
sudo ufw allow 30888
```

### 4.3.2 Startup

The start-up command is:
```shell
sudo crust start 
```

### 4.3.3 Check running status 
Execute the following command to check out the running status of crust:
sudo crust status
The service status at the top of the following window indicates a successful startup:

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/mutinode/4/3.png)

# 5. Storage node configuration and startup
## 5.1 Software requests
### 5.1.1 BIOS settings
	
This section is for storage nodes. In most cases, the SGX (Software Guard Extensions) module of a device is turned off by default, and we need to set it in BIOS. First, we switch the BIOS SGX to "enable", and turn off Secure Boot (some motherboards may not have such an option). If you find the SGX only with a "software enabled" option, please refer to https://github.com/intel/sgx-software-enable.

### 5.1.2 Download crust node installation package
a. Download
```shell
wget https://github.com/crustio/crust-node/archive/v0.7.0.tar.gz
```

b. Unzip
```shell
tar -xvf v0.7.0.tar.gz
```
c. Enter the installation directory
```shell
cd crust-node-0.7.0
```

### 5.1.3 Install Crust service
Please note before installation:
* The program will be installed in the /opt/crust path, please make sure that there is more than 100G of SSD space available in the path
* If you have run Crust incentivized testnet before, please close the program and clear the data before the installation. For details, please refer to section 8.2
* The installation process involves downloading related dependencies and docker images, which may be a little time-consuming and may even fail due to unexpected network problems. If this does occur, please repeat installation actions until it is 100% complete.
* 
The installation command is:
```shell 
sudo ./install.sh --registry cn
```

## 5.2 Node settings
### 5.2.1 Start editing
Execute the following command to edit the node configuration file:
```shell
sudo vim /opt/crust/crust-node/config.yaml
```


### 5.2.2 Account configurations
The multi-node mode supports a topology where one service node corresponds to a maximum of 10 storage nodes. Please configure these storage nodes with the same account identity. Also, modify the value of "backup" and "password" in config.yaml. "backup" is the file backed up when creating a Controller account, and "password" is the password of the Controller account. The format is as follows:
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/5/1.jpg)

### 5.2.3 Modify node name
Modify the "name" in config.yaml. The "name" represents the name of the Crust chain node, which can be named freely (but with no space):
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/mutinode/5.2.png)

### 5.2.4 Storage configurations
Configure the node storage path and capacity by modifying "srd_paths" and "srd_init_capacity". The storage capacity will be reported to Crust network as reserved storage. This will determine the upper limit of the amount that can be guaranteed by others on your chain, as well as the number of orders that you can take. A single node can configure at most 200TB of reserved storage. 

Take this as an example. Suppose that the mounting paths of your two hard disks A and B are /harddisk1 and /harddisk2, and their remaining storage space is 1500G and 600G respectively. You can configure parameters as such: setting "srd_paths" as /harddisk1 and /harddisk2 (absolute path requested here), and setting "srd_init_capacity" as 2000G. After this configuration, the reserved storage capacity reported by you would be 2000G. The configuration is as follows:
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/5/3.png)

## 5.3 Node startup
### 5.3.1 Preparation
First, please make sure that the following interfaces are not occupied: 30888, 19944, and 19933 (the three required by crust chain), as well as 56666 (required by crust API) and 12222 (required by crust sWorker). Then open the P2P port of the chain. The command is:
```shell
sudo ufw allow 30888
```

### 5.3.2 Startup
The start-up command is:
```shell
sudo crust start 
```

### 5.3.3 Check running status 
Execute the following command to check out the running status of crust:
sudo crust status
The status of the top three services in the following window indicate a successful startup:
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/6/1.png)

### 5.3.4 Monitoring 
Execute the following command to monitor the process and press ctrl-c to end:
sudo crust logs sworker
Monitoring logs are as follows:
* The block is being synchronized, which takes time. 
* The identity has been successfully registered on the chain. 
* Remaining storage is being calculated, which takes place in steps. 
* The work has been reported successfully, which takes time. 

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/6/2.png)

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/6/3.png)

# 6. Joining GPOS
## 6.1 Obtain session key
Execute the following command in a service node:
```shell
sudo crust tools rotate-keys
```

The result returned is the session key of the node, please copy it, which will be used in next steps:
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/7/1.png)

## 6.2 Session key settings
Enter CRUST APPs, select "Stake" from "Network" in the navigation bar, click "Account actions", select "Change session keys", click "Set setKeys" on the right, fill in the sessionkey (obtained from 6.1), and send the transaction.
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/en/7.2/7.2.1.png)

![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/en/7.2/7.2.2.png)


## 6.3 To be a validator
Open Crust APPs and perform the "Become a validator" action.
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/en/7.3/7.3.1.png)
 
By the next era, when you can find it (them) in the "Stake overview" or in the "Waiting list", the action is successfully performed.
![](https://crust-data.oss-cn-shanghai.aliyuncs.com/cloud_docImage/maxwell/en/7.3/7.3.2.png)

# 7. Notes and reminders
## 7.1 Restart
If your device needs restarting, or any Crust node related programs need restarting under certain circumstances, please refer to the following steps. It should be noted that this section only includes startup steps of Crust node related programs. Procedures concerning software/hardware environment settings and inspections, such as hard disk mounting, FRP (Fast Reverse Proxy) and FastDFS are not discussed here. Please perform the following actions with a software and hardware system normally operating:
```shell
sudo crust reload
```

## 7.2 Data clearing
If you have run an old version of the test chain before or want to redeploy it, you need to clear data in the following three paths.
* Basic data of Crust are placed in /opt/crust/data by default, please clear the files in it
* Placeholder data are stored in the "srd_paths" you configured earlier, please clear data there
* Node data are stored in /opt/crust/crust-node, please execute the following command to uninstall:
```shell
sudo /opt/crust/crust-node/scripts/uninstall.sh
```
