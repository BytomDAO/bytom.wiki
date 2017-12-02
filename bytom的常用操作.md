### 初始化测试网络配置文件
```bash
$./bytomd init --chain_id testnet
```
![](/home/gavin/Desktop/bytom_init.png)
### 启动节点
```bash
$./bytomd node --wallet.enable
```
![](/home/gavin/Desktop/启动节点同步中.png)
### 使用bytomcli 查看当前信息
```bash
$./bytomcli net-info
```
![](/home/gavin/Desktop/net-info.png)
该图展示了当前节点的邻居节点的相关信息
### 创建账户
```bash
$./bytomcli create-account [account id]
```
![](/home/gavin/Desktop/create-account.png)
这时一定要记住自己的私钥xprv, 和账户account id
### 创建属于你账户的control program
```bash
$./bytomcli create-account-receiver [account id]
```
![](/home/gavin/Desktop/account_control_program.png)
这时可以把你的control program 记下来， 以后有人给你转btm,或者其他资产， 都是通过这个control program转给你
`注意` **接下来只有有btm的人才能给你发送btm(两种途径获得。1，能自己同步完，并且挖到矿。2，找bytom官方要)**
### 转移btm
```bash
$./bytomcli sub-control-receiver-tx [account xprv] [account id] [asset id] [spend amount] [control_program]
```
![](/home/gavin/Desktop/submit_tx.png)
等该交易的块被同步完成时，发送者和接收方都可以用如下命令来查看余额
```bash
$./bytomcli list-balances
```
![](/home/gavin/Desktop/list_somthing.png)
### 发布资产
- 1.创建资产
```bash
$./bytomcli create-asset silver
```
![](/home/gavin/Desktop/create-asset.png)

- 2.发布资产
```bash
$./bytomcli sub-create-issue-tx [account id] [asset id] [issue amount] [asset xprv] [account xprv]
```
![](/home/gavin/Desktop/isue-asset.png)
查看资产
```bash
$./bytomcli list-assets
```
![](/home/gavin/Desktop/list-assets.png)

**转移该资产类似于转移btm,只是asset id 不同**