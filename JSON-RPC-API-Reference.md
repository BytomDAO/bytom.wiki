* [`create-key`](#create-key)
* [`list-keys`](#list-keys)
* [`create-account`](#create-account)
* [`create-account-receiver`](#create-account-receiver)
* [`list-accounts`](#list-accounts)
* [`list-balances`](#list-balances)
* [`list-unspent-outputs`](#list-unspent-outputs)
* [`create-asset`](#create-asset)
* [`list-assets`](#list-assets)
* [`create-access-token`](#create-access-token)
* [`build-transaction`](#build-transaction)
* [`peer-count`](#peer-count)
* [`gas-rate`](#gas-rate)
* [`is-mining`](#is-mining)
* [`get-block-by-height`](#get-block-by-height)
* [`get-block-transactions-count-by-height`](#get-block-transactions-count-by-height)
* [`net-listening`](#net-listening)
* [`net-info`](#net-info)
* [`peer-count`](#peer-count-1)
* [`net-syncing`](#net-syncing)
* [`block-height`](#block-height)
* [`block-hash`](#block-hash)
* [`get-block-header-by-hash`](#get-block-header-by-hash)
* [`get-block-by-hash`](#get-block-by-hash)
* [`get-block-transactions-by-hash`](#get-block-transactions-by-hash)

----

#### `create-key`

##### Parameters

- `String` - *alias*, name of the key.
- `String` - *password*.

##### Returns

- `String` - *alias*, name of the key.
- `String` - *xpub*, pubkey of the key.
- `String` - *file*, file where the key is stored.

##### Example

```js
// Request
curl -X POST http://localhost:9888/create-key -d '{"alias": "alice", "password": "123456"}' 

// Result
{"alias":"alice","xpub":"2d6c07cb1ff7800b0793e300cd62b6ec5c0943d308799427615be451ef09c0304bee5dd492c6b13aaa854d303dc4f1dcb229f9578786e19c52d860803efa3b9a","file":"/home/gavin/work/go/src/github.com/bytom/cmd/bytomd/.bytomd/keystore/UTC--2017-12-25T08-39-25.129997483Z--0bc25047-8eb7-418f-8fdc-c95f622b1a38"}
```

----

#### `list-keys`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/list-keys

// Result
[{"alias":"alias1","xpub":"0e1b0e7913225b9c52628c2021aaf7654c0144eac4f75e3647f353afc5b0c9e0539d03a5ea9eac0ad3848ad53bb8844ae69fab7aa74f71cda767f1d1a2f1b50b","file":"/Users/xlc/go/src/github.com/bytom/cmd/bytomd/.bytomd/keystore/UTC--2017-12-25T08-02-43.325561000Z--67bc9e8b-8b43-4fb4-adc3-dbf5482802c1"},{"alias":"alice","xpub":"48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88","file":"/Users/xlc/go/src/github.com/bytom/cmd/bytomd/.bytomd/keystore/UTC--2017-12-25T08-57-21.097552000Z--96b198f2-e02b-4691-8cb3-1068a6d8282d"},{"alias":"alice1","xpub":"7532ff48963fc8bc158c191b3267ab020a6573dae07719ffcaa1c3ed57bfa4d29d6ffb7bba526ebf9385c10f293ce2cd81ea2ec96196f362024302f2b44a7470","file":"/Users/xlc/go/src/github.com/bytom/cmd/bytomd/.bytomd/keystore/UTC--2017-12-25T08-58-46.337724000Z--c8fe645d-9876-4c28-bd02-58262866b91b"},{"alias":"alice2","xpub":"180aab8bf247932a7cf68da5cc9a873266279155097612f1e5fdda4add88d5e91e2e7ce5b736f3ac933824cdee9effcf1531b90dfcb388e5cc306d14e9a2c85e","file":"/Users/xlc/go/src/github.com/bytom/cmd/bytomd/.bytomd/keystore/UTC--2017-12-25T10-20-57.985434000Z--16f17396-6e0d-4cfe-b41f-03482abbe62e"}]
```

****

#### `create-account`

##### Parameters

- `[]String` - *root_xpubs*, pubkey array.
- `Int` - *quorum*, the threshold of keys that must sign a transaction to spend asset units controlled by the account.
- `String` - *alias*, name of the account.
- `map[string][interface]` - *tags*.
- `String` - *client_token*.

##### Returns

- `String` - *id*, account id.
- `String` - *alias*.
- `[]` - *keys*.

##### Example

```js
// Request
curl -X POST http://localhost:9888/create-account -d '[{"root_xpubs":["2d6c07cb1ff7800b0793e300cd62b6ec5c0943d308799427615be451ef09c0304bee5dd492c6b13aaa854d303dc4f1dcb229f9578786e19c52d860803efa3b9a"],"Quorum":1,"Alias":"aa","Tags":{"test_tag":"v0"},"client_token":"test_token"}]'

// Result
[{"id":"085JTDL4G0A02","alias":"aa","keys":[{"root_xpub":"2d6c07cb1ff7800b0793e300cd62b6ec5c0943d308799427615be451ef09c0304bee5dd492c6b13aaa854d303dc4f1dcb229f9578786e19c52d860803efa3b9a","account_xpub":"af24927b8684443409bef31c951800161d718d2a25de62ec73e2cb75842ae63cd6e293467556cfe1d31b68b96a91623a60d07dd381e1b9499fe3bd0f65287c67","account_derivation_path":["010100000000000000"]}],"quorum":1,"tags":{"test_tag":"v0"}}]
```

----

#### `create-account-receiver`

##### Parameters

- `String` - ID or alias of account.

##### Returns

##### Example

```js
//Request
curl -X POST http://localhost:9888/create-account-receiver -d '{"account_info":"bob","expires_at":"0001-01-01T00:00:00Z"}'

// Result
{"control_program":"766baa20be6dc3a33c6a8e3dc3a99db53f48e04421b25c8da36eb292414b20c1f3cb21135151ad696c00c0","expires_at":"2018-01-26T10:13:53.554885+08:00"}
```

----

#### `list-accounts`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/list-accounts

// Result
[{"alias":"alice","id":"086KQD75G0A02","quorum":1,"key_index":1,"xpubs":["180aab8bf247932a7cf68da5cc9a873266279155097612f1e5fdda4add88d5e91e2e7ce5b736f3ac933824cdee9effcf1531b90dfcb388e5cc306d14e9a2c85e"]},{"alias":"bob","id":"086KQO67G0A04","quorum":1,"key_index":2,"xpubs":["180aab8bf247932a7cf68da5cc9a873266279155097612f1e5fdda4add88d5e91e2e7ce5b736f3ac933824cdee9effcf1531b90dfcb388e5cc306d14e9a2c85e"]}]
```

----

#### `list-balances`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/list-balances

// Result
[{"account_id":"086KQD75G0A02","alias":"alice","balances":[{"asset_id":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","amount":87984000000000}]}]
```

----

#### `list-unspent-outputs`
##### Parameters
##### Returns
##### Example

```js
// Request
curl -X POST http://localhost:9888/list-unspent-outputs

// Result
[{"alias":"alice","output_id":"01c5d6da9136cb88f7d3ca3f258e0efb7dda07774dc728dbf477a14e6de9b7e0","asset_id":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","amount":624000000000,"account_id":"086KQD75G0A02","program_index":5,"program":"cd027809a069766baa20ac8a4a9edff6e3bd3efe5ec6408d698b817702983b5554518709cdefe4094aa35151ad696c00c0","source_id":"fb77ab11fafc5cf0446d552724aed272b71cfc7ac7d032d2b1de8890e482d0be","source_pos":0,"ref_data":"a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a","change":false}]
```

----

#### `create-asset`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/create-asset -d '{"alias":"gold","root_xpubs":["48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88"],"quorum":1,"definition":null,"tags":null,"access_token":""}'

// Result
{"id":"71241722f62d0d1cf33c9ace66a5883b4c07cf6177f4b10487d561b5abbae518","alias":"gold2","issuance_program":"766baa20e4b0d6ba41f8974fff620550aff9e91af7789570d12ece09edef0e083995b1525151ad696c00c0","keys":[{"root_xpub":"48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88","asset
_pubkey":"e4b0d6ba41f8974fff620550aff9e91af7789570d12ece09edef0e083995b152f0b6b3707fc2dfb1d39507f96c1b669d19211caf02b4e89ef81676086265e963","asset_derivation_path":["000200000000000000"]}],"quorum":1,"definition":{},"tags":{}}
```

----

#### `list-assets`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/list-assets

// Result
[{"AssetID":"11d06baec6bcb5275586695d989d60be0f5ce1449954d9ace5818646c1f6d019","Alias":"gold1","VMVersion":1,"IssuanceProgram":"dmuqIPBZgCYvOLOoV6tC3Ea5U9imdesvbX/hUKQUOmn5WjXKUVGtaWwAwA==","InitialBlockHash":"5745f2f3c6b5cf99e874e9d002c6d62fb8bc717461de1b95b6b6b69412010000","ID":"086P0ESVG0A02","Type":"asset","XPubs":["48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88"],"Quorum":1,"KeyIndex":1,"Tags":null,"RawDefinitionByte":"","DefinitionMap":null},{"AssetID":"71241722f62d0d1cf33c9ace66a5883b4c07cf6177f4b10487d561b5abbae518","Alias":"gold1","VMVersion":1,"IssuanceProgram":"dmuqIOSw1rpB+JdP/2IFUK/56Rr3eJVw0S7OCe3vDgg5l
```

----

#### `build-transaction`

There are two kinds of transactions, i.e., `issue` and `spend`. Every transaction requires two steps to complete:

1. `build-transaction`, either issue or spend. The response 
2. `sign-submit-transaction`.

###### `issue`

####### Parameters

####### Returns

####### Example

```js
// Request
curl -X POST http://localhost:9888/build-transaction -d '{"base_transaction":null,"actions":[{"account_id":"086VU4KEG0A02","amount":20000000,"asset_id":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","type":"spend_account"},{"amount":1000,"asset_id":"8688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647ab","type":"issue"},{"account_id":"086VU4KEG0A02","amount":1000,"asset_id":"8688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647ab","type":"control_account"}],"ttl":0}'

// Result
// The following response will be used in the request of sign-submit-transaction step.
{"raw_transaction":"07010002019d01019a01fb77ab11fafc5cf0446d552724aed272b71cfc7ac7d032d2b1de8890e482d0beffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80c0b1ca9412000131cd022c07a069766baa202178450f93d1d2b6da69cc601500a6e333b3dd350525780cf7eb4d03980f34bb5151ad696c00c0a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a000100012c000870504ebd4df97a988688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647abe807004f5745f2f3c6b5cf99e874e9d002c6d62fb8bc717461de1b95b6b6b6941201000000012b766baa20273c3761242d790f334d662eee5dbd3cbded3bd9472fab43fe8ccc8d08e2635a5151ad696c00c000020153ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80e6ecc09412012b766baa20f043e82d4ace89bc78e03a2dc3d01436f26a26c2ddcb3c788579950fd228c5765151ad696c00c00000014f8688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647abe807012b766baa208a9e5964c4169e3c1d7f60cf88705d670aee2309c436ff3581d338d09709bc4f5151ad696c00c0000000","signing_instructions":[{"position":0,"witness_components":[{"type":"signature","quorum":1,"keys":[{"xpub":"bca618ec76a77a5227c1ef64809622200c210efec89f47ae92e923f57e04e387a1985f008c18055b82bc4c870a3e6a53565a7bae1675b188f9dc5437828f6757","derivation_path":["010100000000000000","c206000000000000"]}],"signatures":null}]},{"position":1,"witness_components":[{"type":"signature","quorum":1,"keys":[{"xpub":"bca618ec76a77a5227c1ef64809622200c210efec89f47ae92e923f57e04e387a1985f008c18055b82bc4c870a3e6a53565a7bae1675b188f9dc5437828f6757","derivation_path":["000300000000000000"]}],"signatures":null}]}],"local":true,"allow_additional_actions":false}
```

###### `sign-submit-transaction`

####### Parameters

####### Returns

####### Example

```js
// Request
curl -X POST http://localhost:9888/sign-submit-transaction -d '{"Auth":"123","transaction":{"raw_transaction":"07010002019d01019a01fb77ab11fafc5cf0446d552724aed272b71cfc7ac7d032d2b1de8890e482d0beffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80c0b1ca9412000131cd02bf03a069766baa20cdff1d56e1c170a9f34c00fd9b6009895dbb52ea6169b1515a67847d688e05f25151ad696c00c0a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a0001000193010190012a8ae1942de353edac5fb4003a74dc4f64258991815c529ff857711eb49f18ec8688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647ab840701012b766baa208dde7aebb886ba2257d7cfdbd9b0b9a94008b2a1f02ee1d8416d2878eaefa7e75151ad696c00c0a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a000100030153ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80e6ecc09412012b766baa20f043e82d4ace89bc78e03a2dc3d01436f26a26c2ddcb3c788579950fd228c5765151ad696c00c00000014f8688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647aba006012b766baa208a9e5964c4169e3c1d7f60cf88705d670aee2309c436ff3581d338d09709bc4f5151ad696c00c00000014e8688ab76020123d14eb72ab1324e3a8d6a3cf1b431332c3235470dc764c647ab64012b766baa206018541acd41d8a610fed1e18f2b137e2a49562deb0e636888b9a6a56ad8f5a95151ad696c00c0000000","signing_instructions":[{"position":0,"witness_components":[{"type":"signature","quorum":1,"keys":[{"xpub":"bca618ec76a77a5227c1ef64809622200c210efec89f47ae92e923f57e04e387a1985f008c18055b82bc4c870a3e6a53565a7bae1675b188f9dc5437828f6757","derivation_path":["010100000000000000","5303000000000000"]}],"signatures":null}]},{"position":1,"witness_components":[{"type":"signature","quorum":1,"keys":[{"xpub":"bca618ec76a77a5227c1ef64809622200c210efec89f47ae92e923f57e04e387a1985f008c18055b82bc4c870a3e6a53565a7bae1675b188f9dc5437828f6757","derivation_path":["010100000000000000","6303000000000000"]}],"signatures":null}]}],"local":true,"allow_additional_actions":false}}'

// Result
{"txid":"e1fdacf77b5f2303049719c2bd359791916d640d517cdcc58199aeb292947536"}
```

