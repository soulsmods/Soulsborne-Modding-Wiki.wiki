(Data taken from B3LYP, DSR specific)

The keys used for networking stuff are randomly generated and exchanged with From's server during the login.  
you can find the key at [[141D06928]+550] after you logged in, it's 32 bytes long. The following 48 bytes are the encryption and decryption nonce (24 bytes each). The algorithm is XSalsa20, the first layer of the packet structure is 
```
struct Msg {
    int size;
    char Poly1305[16];
    char data[size - sizeof(size) - sizeof(Poly1305)]
};
```
The data array is usually ~50% zeros so it should be obvious when you decrypted it correctly.

The From server only handles the passive online features like messages, bloodstains etc. and some matchmaking stuff.

[https://google.github.io/flatbuffers/](https://google.github.io/flatbuffers/) is used for de/serialization.

This encryption is independent of the actual P2P messages and encryption.