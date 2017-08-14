## Documents ##
https://github.com/ethereum/go-ethereum/wiki/Private-network

## Build ##
```shell
git clone https://github.com/ethereum/go-ethereum
cd go-ethereum
make geth
sudo ln -s /.../build/bin/geth /usr/local/bin/
```

## Start ##
create account
```shell
geth --datadir ./data/ account new
```

initial chain
```shell
geth --datadir ~/laria-chain/data init ~/laria-chain/genesis.json
```

```shell
geth --identity "Laria" --datadir ~/laria-chain/data --rpc --rpcapi "db,eth,net,web3,personal" --mine --minerthreads=4 console --rpccorsdomain "http://localhost:8000" --networkid="50565566" --unlock 6739b3c2a73af58848c3cdc4c9b55fcf94c0f4fa --bootnodes enode://c2e775008046e077554395ecf9ad999277865143a097f3b21f67659fa0d9a8f8a0b23927e18ea18c24dd32e3a771cabc68c1c8b3332db1aefcd9881ad8d57278@1.160.27.249:30303
```

## Install Explorer ##
```shell
git clone https://github.com/carsenk/explorer

cd explorer
sudo npm install -g bower
npm install
bower install
npm start
```

## TEST Environment ##
genesis.json

```json
{
  "alloc"      : {},
  "coinbase"   : "0x0000000000000000000000000000000000000000",
  "difficulty" : "0x20000",
  "extraData"  : "",
  "gasLimit"   : "0x2fefd8",
  "nonce"      : "0x0000000000000042",
  "mixhash"    : "0x0000000000000000000000000000000000000000000000000000000000000000",
  "parentHash" : "0x0000000000000000000000000000000000000000000000000000000000000000",
  "timestamp"  : "0x00",
  "config": {
    "chainId": 20170419,
    "homesteadBlock": 0,
    "eip155Block": 0,
    "eip158Block": 0
  }
}
```

```shell
geth --datadir=./data init ./genesis.json

geth --identity "Laria" --datadir ./data --nodiscover --rpc --rpcapi "db,eth,net,web3,personal" --rpccorsdomain "null" --keystore "dont_put_secret_files_here_ever"
```

## Explorer ##
https://github.com/etherparty/explorer
