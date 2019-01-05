Welcome to the thor-change2private wiki!
This page records what we edited with the Vechain/thor.

## P2P接入权限管理
P2P网络节点接入管理主要是对内建合约里的授权名单进行P2P网络接入访问的控制，包括Inbound以及Outbound。这部分可以分为两个模块，包括合约模块以及P2P控制逻辑模块。  
 **合约模块**  
P2P接入权限管理的授权名单是实际保存的是节点的ip地址，存放在authority合约中的每一个authority数据结构内，然后以链表的形组织网络中的所有authority数据结构信息。如下图所示，目前authority结构体对应的数据结构如下：  
![输入图片说明](https://images.gitee.com/uploads/images/2018/0912/113218_aeb3e650_1475447.png "绘图2.png")  
 **P2P控制逻辑模块**  

P2P模块的权限管理，在UDP节点发现部分，主要是对需要进行dial的节点做一个名单判断，符合授权的节点才可以建立Outbound连接。在TCP节点主动接入部分，直接可以通过以太坊底层的Netrestrict参数进行授权节点的控制。代码具体的修改如下表所示：

| 文件 | 行数 | 目的 |
| ------ | ------ | ------ |
| cmd/thor/main.go | 163-171 | 从合约里读取权限名单的节点IP，设置权限名单，更新节点连接的状态 | 
| p2psrv/server.go | 81-83 | 新建SetRestrict函数，用于设置权限名单 | 
| p2psrv/server.go | 322-329 | 在dialLoop函数里，对需要进行tryDial的节点进行权限判断 | 
| p2psrv/server.go | 387-397 | 新建DisconnectPeers函数，用于断开不再保存在权限名单里的节点的连接 | 

## 账户控制管理
账户控制模块即通过内置合约维护一个账户列表，只允许在这个账户列表中的账户才可以在网络中发送交易。这部分也分为两个模块，分别是合约模块与控制逻辑模块。  
 **合约模块**  
维护账户列表的内置合约为trader.sol合约。其内部也是通过维护一个链表，链表中的每一个元素可以通过账户地址直接找到，其数据结构如下图：  
![输入图片说明](https://images.gitee.com/uploads/images/2018/0912/113236_67ce301d_1475447.png "绘图3.png")  
 **控制逻辑模块**  

| 文件  | 行数  | 目的  |
|---|---|---|
| txpool/tx_object.go  | 60-64 | 判断交易的签名者是否在我们维护的链表中  |
| thor/consensus/validator.go | 124-128;138-139 | 在验证区块体的时候，判断里面中的每一笔交易是否都是由在列表中的账户签名的  |
| thor/consensus/validator.go | 38-40 | 改变了该函数的传参  |

###发交易不花gas
为了使网络中发交易不花gas，只需做如下修改：

| 文件  | 行数  | 目的  |
|---|---|---|
| thor/params.go  | 49-50  | 设置IntialBaseGasPrice为0  |

 

## BlockInterval代码修改
BlockInterval控制区块的产生速率，原本需要从thor/params.go里当作常量进行读取。于是需要在同文件下定义内建合约里的参数初始化。然后在genesis/testnet.go里对合约进行初始化。最后就需要利用全局搜索对调用blockinterval的地方修改为读取合约内的值。遇到的主要问题是在cmd/thor/node/node.go里需要根据BlockInterval动态修改tiker的值。代码具体的修改如下表所示：

| 文件 | 行数 | 目的 |
| ------ | ------ | ------ |
| thor/params.go | 46-56 | 定义和初始化BlockInterval | 
| genesis/testnet.go | 100-102 | 初始化内建合约 | 
| runtime/runtime.go | 354-355 | 读取合约的blockinterval，传递给tx.OverallGasPrice |
| packer/packer.go | 88-89 | 读取合约参数，传递给sched.Schedule/sched.Updates函数 |
| packer/packer.go | 171-181 | 增加读取合约blockinterval的函数，以供调用 |
| consensus/validator.go | 256-266 | 增加读取合约blockinterval的函数，以供本身文件内的函数调用 |
| consensus/validator.go | 58 | 调用文件内读取合约的方法 |
| consensus/validator.go | 64 | 调用文件内读取合约的方法 |
| consensus/validator.go | 106 | 修改了sched.IsTheTime参数，传递合约Blockinterval值 |
| consensus/validator.go | 110 | 修改了sched.Updates参数，传递合约Blockinterval值 |
| comm/communicator.go | 298-301 | 增加读取合约函数，调用txpool的函数 |
| comm/communicator.go | 80 | 调用读取合约函数 |
| comm/communicator.go | 207 | 调用读取合约函数 |
| txpool/tx_pool.go | 371-382 | 增加读取合约函数 |
| txpool/tx_pool.go | 386-394 | 修改isChainSynced函数，增加一个接收BlockInterval的参数 |
| txpool/tx_pool.go | 97 | 调用isChainSynced函数，传递合约值参数 |
| txpool/tx_pool.go | 168 | 调用isChainSynced函数，传递合约值参数 |
| txpool/tx_pool.go | 310 | 修改txObj.overallGasPrice函数，增加一个接收BlockInterval的参数 |
| txpool/tx_object.go | 52 | 读取合约中的BlockInterval |
| txpool/tx_object.go | 61 | 替换成合约中的BlockInterval |
| txpool/tx_object.go | 103 | 替换成合约中的BlockInterval |
| cmd/thor/node/node.go | 130-133 | 增加读取合约函数，主要是调用packer.go里的合约读取函数 |
| cmd/thor/node/node.go | 148-149 | 读取合约函数值 |
| cmd/thor/node/node.go | 201-206 | 根据合约里的BlockInterval动态修改ticker |
| cmd/thor/node/node.go | 212 | 读取合约函数值 |
| cmd/thor/node/node.go | 361-372 | 修改checkClockOffset函数，新增BlockInterval参数 |
| poa/sched.go | 66-91 | 修改Schedule函数，新增BlockInterval参数 |
| poa/sched.go | 96-110 | 修改IsTheTime函数，新增BlockInterval参数 |
| poa/sched.go | 115-128 | 修改Updates函数，新增BlockInterval参数 |
| tx/work_eval.go | 25-32 | 修改workToGas函数，新增BlockInterval参数 |
| tx/transaction.go | 314-324 | 修改OverallGasPrice函数，新增BlockInterval参数 |
