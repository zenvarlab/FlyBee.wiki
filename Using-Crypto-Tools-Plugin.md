### import crypto tools plugin

```
from plugins.crypto_tools import CryptoTools
```

### using SimpleCrypto

```
simpleCrypt = SimpleCrypto()

# encrypt
encryptedText = simpleCrypt.encode('this is will encrypted with the secret', '12ilris')

# decrypt
decriptedText = simpleCrypt.decode(encryptedText, '12ilris')
```

Want to implements others? join and contribute..