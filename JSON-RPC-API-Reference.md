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
