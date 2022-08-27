# Key Provider

You can obtain a key provider like this : 

_**`KeyProvider.provide(appContext, "Your key alias");`**_

**Different key alias gives you a new key, the same key alias gives you the same key from the android key store**

***

After creating a key provider you can encrypt and decrypt contents with it

_**`myKeyProvider.decrypt(bytes or string);`**_

_**`myKeyProvider.encrypt(bytes or string);`**_