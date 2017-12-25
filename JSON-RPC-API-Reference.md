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
----------------------------------------------------------------------------------------------------------------
#### `create-account`
##### `Parameters`
- 1, root_xpubs, []string - pubkey array.
- 2, Quorum, int - quorum.
- 3, Alias, string - Account name.
- 4, Tags, map[string][interface] - tags.
- 5, client_token, string - client token.

##### `Returns`
- 1, id, string - Account id.
- 2, Alias, string - account alias name.
- 3, keys, []
##### `Example`
``` bash
// Request
curl -d '[{"root_xpubs":["2d6c07cb1ff7800b0793e300cd62b6ec5c0943d308799427615be451ef09c0304bee5dd492c6b13aaa854d303dc4f1dcb229f9578786e19c52d860803efa3b9a"],"Quorum":1,"Alias":"aa","Tags":{"test_tag":"v0"},"client_token":"test_token"}]' -X POST http://localhost:9888/create-account
// Result
[{"id":"085JTDL4G0A02","alias":"aa","keys":[{"root_xpub":"2d6c07cb1ff7800b0793e300cd62b6ec5c0943d308799427615be451ef09c0304bee5dd492c6b13aaa854d303dc4f1dcb229f9578786e19c52d860803efa3b9a","account_xpub":"af24927b8684443409bef31c951800161d718d2a25de62ec73e2cb75842ae63cd6e293467556cfe1d31b68b96a91623a60d07dd381e1b9499fe3bd0f65287c67","account_derivation_path":["010100000000000000"]}],"quorum":1,"tags":{"test_tag":"v0"}}]
```

#### `peer-count`

Returns number of peers currently connected to the client.

##### Parameters

none

##### Returns

integer of number connected peers.

##### Example

----

#### `gas-rate`

Returns the current gas rate.

##### Parameters

none

##### Returns

integer of current gas rate.

##### Example

----

#### `is-mining`

Return `true` if client is actively mining new blocks.

##### Parameters

none

##### Returns

returns `true` if the client is mining, otherwise `false`.

##### Example

----

#### `get-block-by-height`

Returns information about a block by block height.

##### Parameters

`INTEGER`: integer of a block height.

##### Returns

returns block header as well as transactions in a block.

##### Example

----

#### `get-block-transactions-count-by-height`

Returns the count of transactions in a block matching the given block height.

##### Parameters

`INTEGER`: integer of a block height.

##### Returns

integer of the number of transactions in this block.

##### Example

----

#### `net-listening`

Returns `true` if client is actively listening for network connections.

##### Parameters

none

##### Returns

`true` when listening, otherwise `false`.

##### Example

----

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

#### `block-hash`

Returns hash of the most recent block.

##### Parameters

none

##### Returns

string of hash of the most recent block.

##### Example

----

#### `block-height`

Returns height of the most recent block.

##### Parameters

none

##### Returns

integer of height of the most recent block.

##### Example

----
