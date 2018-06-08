# Service API
The Service APIs are provided as a public service.

## Chain
'getdifficulty', 'getblockcount', 'reward', 'lastinterval', 'lastminer', 'totalbtm', 'totaltxnum', 'totaladdrnum'

- http://blockmeta.com/api/v1/chain/getdifficulty

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": "4054491691"
}
```

- http://blockmeta.com/api/v1/chain/getblockcount

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": 33532
}
```

- http://blockmeta.com/api/v1/chain/reward

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": 41250000000
}
```

- http://blockmeta.com/api/v1/chain/lastinterval

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": 36
}
```

- http://blockmeta.com/api/v1/chain/lastminer

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": "bm1qcxg0w7c70tdd46t7dxn204mkyeyudcz063s49e"
}
```

- http://blockmeta.com/api/v1/chain/totalbtm

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": 142083360000000000
}
```

- http://blockmeta.com/api/v1/chain/totaltxnum

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": 70319
}
```

- http://blockmeta.com/api/v1/chain/totaladdrnum

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": 46733
}
```


## Block

- http://blockmeta.com/api/v1/block/<string:block_api>?q=info
- The block_api is **block number** or **block hash**

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": {
    "nonce": 8669928360580,
    "hash": "5ac129e4bd8e24e1d6abadfab6054c34c0e17f27c91a9e071c64302b404c1a1b",
    "bits": 2161727821137910500,
    "transactions": [ --Array of transactions-- ],
    "timestamp": 1524550736,
    "transaction_status_hash": "c9c377e5192668bc0a367e4a4764f11e7c725ecced1d7b6a492974fab1b6d5bc",
    "miner": "bm1qrp2fmpx675e5f5e9vwpscl8e08wpn4wqhrv0zt",
    "height": 1,
    "difficulty": "15154807",
    "version": 1,
    "previous_block_hash": "a75483474799ea1aa6bb910a1a5025b4372bf20bef20f246a2c2dc5e12e8a053",
    "transaction_merkle_root": "a76934fe361132c60c9b0458783e1cf56e57e7519bd38d8bc36cffdb515f8fde",
    "hash_rate": 13340,
    "size": 396
  }
}
```

## Address

- http://blockmeta.com/api/v1/address/<string:address_api>?q=info

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": {
    "txs": [
      "3b0ee1bb5a410a2d97b7c6fb67e67b544728d2210102d86bbcca1144a3ec719c"
    ],
    "block_height": 33539,
    "block_hash": "e335c9e914269dbf4d12f2b87e01436ba9ceaafa137ccbf0f6d97aca922cfc56",
    "asset_balances": {},
    "address": "bm1q8ytaylmgdqt0z6rufywrxpwvct7q67y7tfq07t",
    "balance": 1599500000,
    "recv": 1599500000,
    "sent": 0
  }
}
```

## Transaction

- http://blockmeta.com/api/v1/tx/<string:tx_api>?q=info

```
{
  "status": "success",
  "message": "",
  "code": "200",
  "data": {
    "mux_id": "651088137948bea222a4e2f56d442a8d722b989f238d66f2715b99a8d4edca27",
    "inputs": [
      {
        "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
        "spent_output_id": "112de85a972fe3cc1fc9e449004ec9778ecdd9cf32f0706a18b26f1fe4f3b2c2",
        "control_program": "001494f491feca4a4ac96847aa017ecd6ed288f42c03",
        "asset_definition": {},
        "amount": 482558277780,
        "address": "bm1qjn6frlk2ff9vj6z84gqhantw62y0gtqrsmhtr8",
        "type": "spend"
      }
    ],
    "outputs": [
      {
        "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
        "code": [
          "DUP",
          "HASH160",
          "DATA_20 b61162732771221d317a5a8c97456646a6a20f61",
          "EQUALVERIFY",
          "TXSIGHASH",
          "SWAP",
          "CHECKSIG"
        ],
        "control_program": "0014b61162732771221d317a5a8c97456646a6a20f61",
        "asset_definition": {},
        "amount": 3319297801,
        "address": "bm1qkcgkyue8wy3p6vt6t2xfw3txg6n2yrmpt20s5l",
        "position": 0,
        "type": "control",
        "id": "4c00ae47be046e19fb4ce92cbd1495e7912de5974c95208b95fb42b64c1bd0c1"
      },
      {
        "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
        "code": [
          "DUP",
          "HASH160",
          "DATA_20 8ff0e4c67a722f42925c92b465c46ff61c26d1e7",
          "EQUALVERIFY",
          "TXSIGHASH",
          "SWAP",
          "CHECKSIG"
        ],
        "control_program": "00148ff0e4c67a722f42925c92b465c46ff61c26d1e7",
        "asset_definition": {},
        "amount": 479238541379,
        "address": "bm1q3lcwf3n6wgh59yjuj26xt3r07cwzd508zedhvy",
        "position": 1,
        "type": "control",
        "id": "b5a08754492c722d68ebd919d63e303beb5abe838be5ae8cc14d2e51f49409d0"
      }
    ],
    "status_fail": false,
    "time_range": 33573,
    "block_hash": "95693ba73bce6c38bb74897a9e34f417060b209c0e48915df9ad29d8a58ed3d1",
    "version": 1,
    "block_height": 33525,
    "id": "e1f479b03a0c67dd1ba58af24a8f42585c6bcd398c942120fb5e733cd6784af1",
    "size": 335
  }
}
```
