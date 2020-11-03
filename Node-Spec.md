
Note: For storage nodes in single-node and multi-node form, the CPU needs to support SGX:
- Before starting, please use the following methods to detect whether your CPU supports SGX. 
  - Script Detection: https://github.com/crustio/crust/wiki/Check-TEE-supportive
  - Official Website Detection: https://www.intel.com/content/www/us/en/search.html 
- Some motherboards only support SGX's software enabled method, please refer to this link: https://github.com/intel/sgx-software-enable
- The BIOS of some motherboards does not have an option to enable SGX, please confirm before purchasing or configuring.


<br>

## Single-Node Hardware Spec


![SingleNodeSpec](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/nodespec/singlenode.png)



<br>








## Multi-Node Form Hardware Spec
In the multi-node form, all nodes are in a LAN with a fixed IP. The LAN has a block node that maintains the Crust chain, and multiple storage nodes.


### Service Node

![ServiceNodeSpec](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/nodespec/servicenode.png)


<br>

### Work Node

![WorkNodeSpec](https://crust-data.oss-cn-shanghai.aliyuncs.com/wiki/nodespec/worknode.png)