Welcome to the bytom wiki!

### 在运行bytomd 的前提下

### 1，创建资产私钥：
``` bash
$ ./bytomcli create-key <asset key name> <password>
Address: <address>,  XPub: <asset pubkey>
```
### 2，创建账户私钥：
``` bash
$ ./bytomcli create-key <account key name> <password>
Address: <address>,  XPub: <account pubkey>
```
### 3, 用现有资产私钥绑定资产：
``` bash
$ ./bytomcli bind-asset <asset name> <asset pubkey>
xpub:6a6a93b8abf8a77dac325429b77006f7ca4374c42f2d152a2c7be6d0b429a97962acf54faf5dad95ffa2534a863b554ec4975d30ebc864ab9f7147986b8264ce
responses:[{{2331932228613219165 8394039601664127962 3901697393062853629 3240869219834893145} gold [118 107 170 32 65 9 11 141 133 22 116 95 216 148 249 126 51 160 136 237 118 185 81 14 122 173 206 217 134 65 99 30 55 97 172 238 81 81 173 105 108 0 192] [0xc4204ca1c0] 1 0xc4204cc220 0xc4204cc240 true}]
asset id:205cb001bec6a35d747d9e8b4fc073da36259d1b5e943bfd2cf9e16273c19359
```
### 4, 用现有账户私钥绑定账户：
``` bash
$ ./bytomcli bind-account <account name> <account pubkey>
xpub:02333c7f05b8cc54fb928d7c0ca849cfaf878cdfe3ec58e729a721ef9a5734a4e26b55ac9a0f191f5cad661c0d670c07696b2553618f25e9da1d8fa5b499e590
responses:{acc05GI7N8PG0A06 alice [0xc4200d66e0] 1 0xc4204fe220}
account id:acc05GI7N8PG0A06
```