Alpha Layer Control Panel is a web3.js interface allowing the visitor to manipulate his "Alpha Layer" informations.
If you build a dapp basing your public informations on the Alpha Layer (a good sharing phylosphy), you don't need to create a proprietary interface, just drive your customer to the control panel with a simple link-button:

You can get a simple LIST of Layers or a complete control panel interface:


***


**LISTING LAYERS LABEL** (find the Layer you need)

LIST ALL LAYERS

http://alphalayer.xyz?list=all&all=1

LIST exposed STRING LAYERS

http://alphalayer.xyz?list=1&all=1

LIST exposed BOOL LAYERS

http://alphalayer.xyz?list=2&all=1

LIST exposed UINT LAYERS

http://alphalayer.xyz?list=3&all=1

LIST exposed ADDRESS LAYERS

http://alphalayer.xyz?list=4&all=1



***



**CONTROL PANEL**

SHOW ALL AVAILABLE LAYERS

http://alphalayer.xyz?all=1

SHOW Some String Layers associated to your current wallet

http://alphalayer.xyz?str=1,3,5

SHOW String Layer 21 associated to your selected wallet
(layer 21 is empty and can't be rewritten until someone brings it to life giving it a label)

http://alphalayer.xyz?str=21

SHOW various Layers

http://alphalayer.html?all=1&str=1,3,5,21&addr=1&bool=1,6&uint=2

SHOW VARIOUS LAYERS FOR A GIVEN ADDRESS

http://alphalayer.xyz?all=1&str=1,3,5,21&addr=1&bool=1,6&uint=2&target=0x4ac5ed4b31f4f0e16bd96bf2d9f96200d7c266af



Once the customer updated the specific field, he can close the control panel and go back to your dapp.