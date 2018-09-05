First, we need dowload the client to init the device.

[download url](https://wookong-solo.nbltrust.com/#/en/home) 

When the PIN has been set and seed has been generated, we could see address for BTC ETH... in the client

Then we could get EOS address and make signature in an electron based program. The refernce code is in

[https://github.com/extropiescom/Sabre.git](https://github.com/extropiescom/Sabre.git)

The mideware dll EWallet.dll is imported in dllfunction.js as

_const DLLAPI = ffi.Library(path.resolve(process.env.LIBDIR, "EWallet.dll"), {_

Entry point of sourecode is test.js

we can see eos.signTx(actions).

Transcatin data is orgnised in this function, but we suppose this is not needed in scatter. When we have the txdata padded, we can call EOSTXSign to make the signature. Derive path '...wallet_conf.eos.testnet.derivePathPrefix' is in configs. 

Note that EOSTXSign will connect the device automatically. If we want monitor the device mount/unmount event, code in usbDetect.js could help.

_module.exports = { testUSBInit, setDetectCallback };_

A callback should be set and szDevName will be passed to it for connecting device for PAEW_InitContextWithDevName in EOSTXSign.

To get the address, we can reference the code in test.js. Function GetAddress. It is basically the same process flow as signTX but only get address.  Device is also automatically connected in this function.
 


