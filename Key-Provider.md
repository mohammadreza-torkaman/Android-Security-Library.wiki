# Key Provider

You can obtain a key provider like this : 

`KeyProvider.provide(appContext, "Your key alias");`

**Different key alias gives you a new key, the same key alias gives you the same key from the android key store**

***

After creating a key provider you can encrypt and decrypt contents with it

`myKeyProvider.decrypt(bytes or string)`

`myKeyProvider.encrypt(bytes or string)`