* [`create-key`](#create-key)
* [`list-keys`](#list-keys)
* [`create-account`](#create-account)
* [`list-accounts`](#list-accounts)
* [`list-balances`](#list-balances)
* [`list-unspent-outputs`](#list-unspent-outputs)
* [`create-asset`](#create-asset)
* [`list-assets`](#list-assets)
* [`create-access-token`](#create-access-token)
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
[{"AssetID":"11d06baec6bcb5275586695d989d60be0f5ce1449954d9ace5818646c1f6d019","Alias":"gold1","VMVersion":1,"IssuanceProgram":"dmuqIPBZgCYvOLOoV6tC3Ea5U9imdesvbX/hUKQUOmn5WjXKUVGtaWwAwA==","InitialBlockHash":"5745f2f3c6b5cf99e874e9d002c6d62fb8bc717461de1b95b6b6b69412010000","ID":"086P0ESVG0A02","Type":"asset","XPubs":["48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88"],"Quorum":1,"KeyIndex":1,"Tags":null,"RawDefinitionByte":"","DefinitionMap":null},{"AssetID":"71241722f62d0d1cf33c9ace66a5883b4c07cf6177f4b10487d561b5abbae518","Alias":"gold1","VMVersion":1,"IssuanceProgram":"dmuqIOSw1rpB+JdP/2IFUK/56Rr3eJVw0S7OCe3vDgg5lbFSUVGtaWwAwA==","InitialBlockHash":"5745f2f3c6b5cf99e874e9d002c6d62fb8bc717461de1b95b6b6b69412010000","ID":"086P0ESVG0A02","Type":"asset","XPubs":["48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88"],"Quorum":1,"KeyIndex":1,"Tags":null,"RawDefinitionByte":"","DefinitionMap":null},{"AssetID":"8bfa5012331675d496ff940982b4dfdb8639c3171ff78b86107445111ab18f9f","Alias":"gold1","VMVersion":1,"IssuanceProgram":"dmuqIAe5JosaGPPiaVW0M2k91I3k3Sa9KGgVUzl7ZngxzXpcUVGtaWwAwA==","InitialBlockHash":"5745f2f3c6b5cf99e874e9d002c6d62fb8bc717461de1b95b6b6b69412010000","ID":"086P0ESVG0A02","Type":"asset","XPubs":["48139997409777f0e2d97f38cd4a6e81a5f81ea50c46cbb395d0dfd41ecc6855153fe28a0d1b379c1cda9f8b4f6f4fe4bec7f73ad2b18af63c0674ef62dfdf88"],"Quorum":1,"KeyIndex":1,"Tags":null,"RawDefinitionByte":"","DefinitionMap":null}]
```

----

#### `create-access-token`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/create-access-token -d '{"id":"10","type":""}'

// Result
{"accessToken":"10:ad22d2ca50a1ecc174cab1d1f8288a3552b24b72ef53748f8d90b55c7d474302"}
```


----

#### `peer-count`

Returns number of peers currently connected to the client.

##### Parameters

none

##### Returns

- `Integer` - number of connected peers.

##### Example

----

#### `gas-rate`

Returns the current gas rate.

##### Parameters

none

##### Returns

integer of current gas rate.

##### Example

```js
// Request
curl -X POST http://localhost:9888/gas-rate

// Result
{"gasRate":1000}
```

----

#### `is-mining`

Return `true` if client is actively mining new blocks.

##### Parameters

none

##### Returns

returns `true` if the client is mining, otherwise `false`.

##### Example

```js
// Request
curl -X POST http://localhost:9888/is-mining

// Result
{"isMining":true}
```

----

#### `get-block-by-height`

Returns information about a block by block height.

##### Parameters

`INTEGER`: integer of a block height.

##### Returns

returns block header as well as transactions in a block.

##### Example

```js
// Request
curl -X POST http://localhost:9888/get-block-by-height -d 100

// Result
{"block_header":{"version":1,"serialized_size":53,"height":100,"previous_block_id":"ca4281bc18c66c510412317dba109fc1fd7d0afb40718bbc8ac3a485d80a0000","seed":"ca4281bc18c66c510412317dba109fc1fd7d0afb40718bbc8ac3a485d80a0000","timestamp_ms":1513924856967,"transactions_root":"a0216afa9c71993ea4d3d49fcd7134046863a453209221510a30ef0dc783ffad","assets_root":"
5c1b7b129da5a98058cb30d6e8d7f31c47f30da3c32c5c6411bc0f224145774c","nonce":41131,"bits":2161727821138738707},"transactions":[{"inputs":null,"outputs":[{"source":{"ref":"fb77ab11fafc5cf0446d552724aed272b71cfc7ac7d032d2b1de8890e482d0be","value":{"asset_id":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","amount":624000000000}},"control_program":{"vm_version":1,"co
de":"zQFqoGk="},"data":"a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a"}]}]}
```

----

#### `get-block-transactions-count-by-height`

Returns the count of transactions in a block matching the given block height.

##### Parameters

`INTEGER`: integer of a block height.

##### Returns

integer of the number of transactions in this block.

##### Example

```js
// Request
curl -X POST http://localhost:9888/get-block-transactions-count-by-height -d 100

// Result
{"count":1}
```

----

#### `net-listening`

Returns `true` if client is actively listening for network connections.

##### Parameters

none

##### Returns

`true` when listening, otherwise `false`.

##### Example

----

#### `net-info`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/net-info

// Result
{"listening":true,"syncing":true,"peer_count":0}
```

#### `peer-count`

Returns number of peers currently connected to the client.

##### Parameters

none

##### Returns

integer of the number of connected peers.

##### Example

----

#### `net-syncing`

Returns `true` if network is still syncing.

##### Parameters

none

##### Returns

`true` when syncing, otherwise `false`.

##### Example

----

#### `block-height`

Returns height of the most recent block.

##### Parameters

none

##### Returns

integer of height of the most recent block.

##### Example

```js
// Request
curl -X POST http://localhost:9888/block-height

// Result
{"blockHeight":2384}
```

----

#### `block-hash`

Returns hash of the most recent block.

##### Parameters

none

##### Returns

string of hash of the most recent block.

##### Example

```js
// Request
curl -X POST http://localhost:9888/block-hash

// Result
{"blockHash":"aca443936a906a6ae34a13c8a4719e5824f0ae44658429c887f8c0e710000000"}
```
----

#### `get-block-header-by-hash`

Returns the header of block matching the given hash.

##### Parameters

- `String` - block hash.

##### Returns

header of block.

##### Example

```js
// Request
curl -X POST http://localhost:9888/get-block-header-by-hash -d '"b9fbbebf6e8f497067b99f72a6a6119a3232abdeadc402fe639c2e2df4000000"'

// Result
{"version":1,"serialized_size":97,"height":2456,"previous_block_id":"5a04caea41caa2b2c86b782989396ce0812363fd97a5b9293c248f61da000000","seed":"5a04caea41caa2b2c86b782989396ce0812363fd97a5b9293c248f61da000000","timestamp_ms":1514264054972,"transactions_root":"b203a04c3200ce2950f78df3f42710a654e250082a5dcb986aac7719ce61fec2","assets_root":"cbc1457d8700fba
792faf2f65c0451af881add4b53519acc4c5e9e3db4037a02","nonce":3669881,"bits":2161727821137909566}
```
----

#### `get-block-by-hash`

##### Parameters

##### Returns

##### Example

```js
// Request
curl -X POST http://localhost:9888/get-block-by-hash -d '"b9fbbebf6e8f497067b99f72a6a6119a3232abdeadc402fe639c2e2df4000000"'

// Result
{"block_header":{"version":1,"serialized_size":97,"height":2456,"previous_block_id":"5a04caea41caa2b2c86b782989396ce0812363fd97a5b9293c248f61da000000","seed":"5a04caea41caa2b2c86b782989396ce0812363fd97a5b9293c248f61da000000","timestamp_ms":1514264054972,"transactions_root":"b203a04c3200ce2950f78df3f42710a654e250082a5dcb986aac7719ce61fec2","assets_root":
"cbc1457d8700fba792faf2f65c0451af881add4b53519acc4c5e9e3db4037a02","nonce":3669881,"bits":2161727821137909566},"transactions":[{"inputs":null,"outputs":[{"source":{"ref":"fb77ab11fafc5cf0446d552724aed272b71cfc7ac7d032d2b1de8890e482d0be","value":{"asset_id":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff","amount":624000000000}},"control_program":{"vm_version":1,
"code":"zQKeCaBpdmuqIDbJ/mcK4VyU56AIGnmMM3p8s4F1gYGGJmgjWmp7dZNuUVGtaWwAwA=="},"data":"a7ffc6f8bf1ed76651c14756a061d662f580ff4de43b49fa82d80a4b80f8434a"}]}]}
```

----

#### `get-block-transactions-by-hash`

##### Parameters

##### Returns

##### Example