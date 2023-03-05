# Welcome to the SSL-TLS wiki!


SSL (Secure Socket Layer) is a protocol used to secure the connection between 2 entities.
TLS(Transport Layer security) is a more secured version of SSL.
both are used interchangeably to refer the same thing
this protocol does 2 functions
  1.Encrypts the communication
  2.Verify the remote user's identity
  
 How HTTPS works using TLS
1. First TCP handshake occurs(TCP SYN,TCP SYN+ACK,TCP ACK)
1. Client send the hello message with its supported TLS versions and cypher
1. Server sends its certificate which includes its identity and public key
1. client encrypts its symmetric session key using server's public key and send it
1. server decrypts the session key using it's private key
1. Finally data transferring happens between 2 entities securely 
  
 


