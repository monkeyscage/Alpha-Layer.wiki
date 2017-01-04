Using Alpha Library is very easy.
When you want to show on the screen informations belonging to a given augmented wallet/contract, you can do it in 4 simple steps:

**1. import AlphaLibrary.js in your dapp**

**2. create a div like this:**

`<div id="name"></div>`

**3. Now find out the INDEX of the "NAME Layer"** (there are 4 groups [string(1), uint(2), bool(3), address(4)] and NAME is a STRING)

go to: http://etherscape.io/alphalayer.html?list=1&all=1   

_//where: list=1 is the STRING group 1, and all=1 lists all layers_

**4. Now call:**

`loadAlphaString("#name",1,WALLET-DAPP-ADDRESS);`

_//where 1 is the INDEX of NAME Layer_

_option 2:_

`loadAltAlphaString("#name",1,WALLET-DAPP-ADDRESS,"no name found sorry!");`

//if no string found sets the ALTernative string


Alpha Library includes other similar read functions for address, bool, uint.

As well a couple ready functions used to pull urls and apply images and backgrounds.

You can easy write your own.

Write functions aren't strictly needed.

When your customers wants to change his name or image you just push him to Alpha Layer Control Panel:

http://etherscape.io/alphalayer.html?str=1,6

You can specify a wallet in case you want the owner of a dapp or alternative wallet to modify data associated to that dapp/altwallet

http://etherscape.io/alphalayer.html?str=1,6&w=WALLET-DAPP-ADDRESS