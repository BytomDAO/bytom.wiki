# Command Line Options

[ [English]() | [中文](https://github.com/boy-good/rpc/wiki/3.btm%E7%9A%84cli%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E) ]

* [create-key](#create-key)
* [list-keys](#list-keys)
* [delete-key](#delete-key)
* [create-account](#create-account)
* [list-accounts](#list-accounts)
* [delete-account](#delete-account)
* [create-account-receiver](#create-account-receiver)
* [list-addresses](#list-addresses)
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

## create-account

|      Function      |           Description           |
| :------------: | :----------------------: |
| create-account |         create account         |
|    **Parameters**    |                          |
|     alias      |          account alias          |
|    xpub(s)     |           public key           |
|    **Return**    |                          |
|     alias      |          account alias          |
|       id       |          account id          |
|   key_index    | the index of account in node |
|     quorum     |          number of signatures       |
|     xpubs      |       public key        |

**Example** `./bytomcli create-account test 81b6150ee90b7936a8b21f7f3e5028d9060aef1cc633c13cbbb21183bbf66f3b484bf876468b4278f1421f9b66d55d6a4d71542e20faf908590a39d4e96cc0ed`

## list-accounts

|     Function      |              Description              |
| :-----------: | :------------------------------: |
| list-accounts |        get all accounts in your node       |
|   **Parameters**    |                                  |
|      无       |                                  |
|   **Return**    |         return obj array below         |
|      id       |              帐户id              |
|     alias     |              账户名              |
|   key_index   |     帐户在钱包节点中的索引值     |
|    quorom     | 签名数，即发送交易时所需的密钥数 |
|     xpubs     |             公钥数组             |

**Example** `./bytomcli list-accounts`

## delete-account

|              Function              | Description                  |
| :----------------------------------: | ------------------------------ |
| delete-account（alias \| accountID） | delete account                 |
|               **Parameters**              |                          |
|          alias or accountID          | account alias or account id   |
|               **Return**               |                             |
|     Successfully delete account      | the success prompt of delete  |
|         fail to find account         | the error of delete |

**Example** `./bytomcli delete-account test  or  ./bytomcli delete-account 0E96GEA9G0A04`

## create-account-receiver

| Function                         | Description                   |
| -------------------------------- | --------------------- |
| create-account-receiver（alias \| accountID） | create new address for account             |
| **Parameters**                                      |                                |
| alias                     | mandatory:account alias               |
| accountID                 | optional， account id                 |
| **Return**                      |                                |
| address                         | address                          |
| control_program                 | used for transaction |

**Example** `./bytomcli create-account-receiver zhang or ./bytomcli create-account-receiver zhang 0DV0J74K00A02`

## list-addresses

|       Function             |          Description                   |
| :---------------------------: | :----------------------------------------: |
| list-addresses（alias \| id） |    get all addresses in a account     |
|           **Parameters**            |                               |
|             alias \ id            |           account alias or id    |
|           **Return**            |  return the object array below      |
|         account_alias         |                account alias         |
|          account_id           |             account id                |
|            address            |             address                  |
|            change             | if addresschange when the account change，default true |

**Example** `./bytomcli list-addresses --alias zhang or ./bytomcli list-addresses --id 0DV0J74K00A02`