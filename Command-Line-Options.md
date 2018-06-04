# Command Line Options

[ [English]() | [中文](https://github.com/boy-good/rpc/wiki/3.btm%E7%9A%84cli%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E) ]

* [create-key]
* [list-keys]
* [list-assets]
* [delete-key]
* [create-account]
* [list-accounts]
* [delete-account]
* [create-account-receiver]
* [list-addresses]
* [validate-address]
* [create-asset]
* [get-asset]
* [list-assets]
* [list-balances]
* [create-access-token]
* [list-access-tokens]
* [check-access-token]
* [get-block-count]
* [get-block-hash]
* [get-block]
* [get-difficulty]

more API detail:  [API Reference](https://github.com/bytom/bytom/wiki/API-Reference)

## create-key 

|             Function              |          Description          |
| :---------------------------: | :--------------------: |
| create-key（alias，password） | create key  |
|           **Parameters**            |                        |
|             alias             |        key alias        |
|           password            |        key password        |
|           **Returns**            |                        |
|             alias             |        key alias        |
|             xpub              |     public key     |
|             file              |   key file path   |

**Example**
`./bytomcli create-key wen 123456`

## list-keys

|   Function    |         Description         |
| :-------: | :------------------: |
| list-keys | acquire all the keys in node |
| **Parameters**  |                      |
|    无     |                      |
| **Returns**  |   return the object array   |
|   alias   |       key alias       |
|   xpub    |    public key    |
|   file    |  key file path  |

**Example**
`./bytomcli list-keys`

## delete-key

|                Function           |           Description      |
| :-----------------------------------------: | :----------------------: |
|        delete-key（xpub，password）         |         delete key       |
|              **Parameters**                |                          |
|                    xpub                     |      public key      |
|                  password                   |   password   |
|                  **Return**                |                          |
|           Successfully delete key          |      delete success      |
|       key not found or wrong password     | public error or not found |
| could not decrypt key with given passphrase |     wrong password     |

**Example** `./bytomcli delete-key 7b328361cb360a2dbd289b4fcc94f38b6dcf4b1f1469a96489950146e8d7feb2d8d5254c3d2f6bd0c6cd6ea7be08d5f7672e8bc49c3a9c3b67ad3f8190d1be79 123456`