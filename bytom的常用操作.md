### 初始化测试网络配置文件
``` bash
$./bytomd init --chain_id testnet
```
![初始化测试网络配置文件](http://upload-images.jianshu.io/upload_images/8388133-ab9630034a05854a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 启动节点
```bash
$./bytomd node --wallet.enable
```
![启动节点同步中](http://upload-images.jianshu.io/upload_images/8388133-baa089059aa4c878.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 使用bytomcli 查看当前信息
```bash
$./bytomcli net-info
```
![查看邻居节点信息](http://upload-images.jianshu.io/upload_images/8388133-f6340a8a5810426a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
该图展示了当前节点的邻居节点的相关信息

### 创建账户
```bash
$./bytomcli create-account [account id]
```
![创建账户](http://upload-images.jianshu.io/upload_images/8388133-4b0f5ca432a95939.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

这时一定要记住自己的私钥xprv, 和账户account id

### 创建属于你账户的control program
```bash
$./bytomcli create-account-receiver [account id]
```
![创建资产转移control program](http://upload-images.jianshu.io/upload_images/8388133-f6aa07d1342eaa68.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

`注意：` 这时可以把你的control program 记下来， 以后有人给你转btm,或者其他资产， 都是通过这个control program转给你

`注意：` 接下来只有有btm的人才能给你发送btm(两种途径获得。1，能自己同步完，并且挖到矿。2，找bytom官方要)

### 转移btm
```bash
$./bytomcli sub-control-receiver-tx [account xprv] [account id] [asset id] [spend amount] [control_program]
```
![btm转移](http://upload-images.jianshu.io/upload_images/8388133-feabb8a25e739d9e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
等该交易的块被同步完成时，发送者和接收方都可以用如下命令来查看余额
```bash
$./bytomcli list-balances
```
![list-balances](http://upload-images.jianshu.io/upload_images/8388133-35cc6e3b01ef5442.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 发布资产
- 1.创建资产
```bash
$./bytomcli create-asset silver
```
![创建资产](http://upload-images.jianshu.io/upload_images/8388133-916970be67bcde8e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 2.发布资产
```bash
$./bytomcli sub-create-issue-tx [account id] [asset id] [issue amount] [asset xprv] [account xprv]
```
![发布资产](http://upload-images.jianshu.io/upload_images/8388133-1e16fbfd495de45c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 3.查看资产
```bash
$./bytomcli list-assets
```
![查看资产](http://upload-images.jianshu.io/upload_images/8388133-d0b56189cb5987c6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**转移其他资产类似于转移btm，只是asset-id 不同**
