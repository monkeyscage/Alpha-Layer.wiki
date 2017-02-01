It is possible to allow a third party to modify your informations.
This may be needed in various situations:

1. You want to control AlphaLayer for all your dapps and wallets using a unique wallet.

2. A third party dapp needs to change (may be in real time?) the informations (usually on a single specific layer)

# 

In order to allow a dapp/wallet on all your layers, you call AlphaLayer this way:

http://alphalayer.xyz/?allow=all&control=0x4ac5ed4b31f4f0e16bd96bf2d9f96200d7456456&target=0x8DC0A23BFf4668F5679bb298939259D03A25ca79

where:

**ALLOW**=all will allow **CONTROL** to write all layers in behalf of **TARGET**

# 

Allow a dapp/wallet to write on one or more specific STRING layers:

http://alphalayer.xyz/?allow=1&str=1,3&control=0x4ac5ed4b31f4f0e16bd96bf2d9f96200d7456456&target=0x8DC0A23BFf4668F5679bb298939259D03A25ca79

where:

**ALLOW**=1 will allow **CONTROL** to write layers 1 and 3 (**STR**) in behalf of **TARGET**