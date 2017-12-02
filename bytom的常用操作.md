### 初始化测试网络配置文件
``` bash
$./bytomd init --chain_id testnet
```
![初始化测试网络配置文件](http://upload-images.jianshu.io/upload_images/8388133-7721b9a9087fa4e8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 启动节点
```bash
$./bytomd node --wallet.enable
```
![启动节点](http://upload-images.jianshu.io/upload_images/8388133-68d4c471820077c7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 使用bytomcli 查看当前信息
```bash
$./bytomcli net-info
```
![查看邻居节点信息](http://upload-images.jianshu.io/upload_images/8388133-0d04a9875324c247.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
该图展示了当前节点的邻居节点的相关信息

### 创建账户
```bash
$./bytomcli create-account [account id]
```
![创建账户](http://upload-images.jianshu.io/upload_images/8388133-8546e0fac92798a4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

这时一定要记住自己的私钥xprv, 和账户account id

### 创建属于你账户的control program
```bash
$./bytomcli create-account-receiver [account id]
```
![创建资产转移control program](http://upload-images.jianshu.io/upload_images/8388133-492a13817983ca16.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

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
![list-balances](http://upload-images.jianshu.io/upload_images/8388133-da0fdefd23b6eec6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 发布资产
- 1.创建资产
```bash
$./bytomcli create-asset silver
```
![创建资产](http://upload-images.jianshu.io/upload_images/8388133-09e4fbc4d66e4392.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 2.发布资产
```bash
$./bytomcli sub-create-issue-tx [account id] [asset id] [issue amount] [asset xprv] [account xprv]
```
![发布资产](http://upload-images.jianshu.io/upload_images/8388133-1e16fbfd495de45c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 3.查看资产
```bash
$./bytomcli list-assets
```
![查看资产](http://upload-images.jianshu.io/upload_images/8388133-4c3d26473ab0df6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**转移其他资产类似于转移btm，只是asset-id 不同**
