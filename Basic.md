## 

![image](https://user-images.githubusercontent.com/69865283/188172128-49dde4cf-66c7-4dc0-b067-9335357a4f0d.png)

![image](https://user-images.githubusercontent.com/69865283/188293310-61b70d92-4685-46cf-9677-37ca5e57b411.png)

**SSL/TLS can also protect other data transfer.**

* SSL VPN 

![image](https://user-images.githubusercontent.com/69865283/188293424-30fd8288-824c-4853-b1f8-fb9c5aaabba0.png)


![image](https://user-images.githubusercontent.com/69865283/188293538-7e4e7c66-3643-4a74-ac6d-3e84c6377228.png)

![image](https://user-images.githubusercontent.com/69865283/188293575-7cd2508a-47e0-48c3-a4a3-83b1ff78e843.png)

![image](https://user-images.githubusercontent.com/69865283/188293583-a436ee97-5271-4e86-a0bd-071b3240f665.png)


![image](https://user-images.githubusercontent.com/69865283/188293603-60837261-69ba-4d3c-8d5e-960469e0f941.png)


### Anti-Replay

Since the Man in the Middle, is not able to **read** and **modify** the HTTPS data. But he could duplicate(copy) the packet and sent to the wire again. By doing so, if the duplicated packet is the Bank transaction then it may be repeated multiple times. To avoid that **Anti-Replay** is used.

* Anti-Replay provides with the builtin Sequence number. So that when the receiver notices the duplicate Seq number it will just ignores that.

* The Sequence number is also encrypted and hashed.

![image](https://user-images.githubusercontent.com/69865283/188293977-395b5918-0b84-4e1c-b64d-d2fd73c73347.png)

### Non-Repudiation

**Non-repudiation** is the assurance that someone cannot deny the validity of something. Non-repudiation is a legal concept that is widely used in information security and refers to a service, **which provides proof of the origin of data and the integrity of the data**. In other words, non-repudiation makes it **very difficult to successfully deny who/where a message came from as well as the authenticity and integrity of that message**.

![image](https://user-images.githubusercontent.com/69865283/188294039-31baecb9-82bb-4bce-ab14-b952ce411d4f.png)


### Key Players

![image](https://user-images.githubusercontent.com/69865283/188294629-1146fd61-f2d2-4326-bae5-94cc1f8534ee.png)


* Server will always be authenticated by its certificate.

* But the Client is rarely authenticated with its Certificate, but is authenticated by the username, password authentication.

**When the Client and the Server both authenticated with the Certificate then its called Mutual SSL Authentication**

![image](https://user-images.githubusercontent.com/69865283/188294215-ee10a96c-28be-4fbf-9089-d5fa2dc0884a.png)


![image](https://user-images.githubusercontent.com/69865283/188294527-f48cf77c-d4ba-4413-837e-2e878df7e246.png)

### Hashing

![image](https://user-images.githubusercontent.com/69865283/188294698-e3731723-22cc-4317-96e2-9529bff93a03.png)

![image](https://user-images.githubusercontent.com/69865283/188294714-17dd98f1-0361-4498-8dc1-6615312bc8e9.png)

***Note** The Hashing algorithm used in the above example is only for understanding purpose, also its not even an Hasing algorithm.

![image](https://user-images.githubusercontent.com/69865283/188294790-8cde04a4-b49e-4d74-8453-71d92227ca91.png)

[Hashing in Ubuntu](https://github.com/LogeshVel/Bash-ShellScripting/wiki/Advanced#hashing)

#### Collisions

![image](https://user-images.githubusercontent.com/69865283/188297965-2ce52268-f6f6-4365-bd00-0e39a3b400f4.png)

**Below is the example demonstrates with the help of imaginary hashing algorithm**

![image](https://user-images.githubusercontent.com/69865283/188298016-3b1e5d8b-ce1b-4541-baa2-cd7d72a72984.png)

![image](https://user-images.githubusercontent.com/69865283/188298144-ac546560-08bd-47dd-b3fb-12930c731c16.png)

### Data Integrity

![image](https://user-images.githubusercontent.com/69865283/188298229-fe62fbd9-9f92-44c0-ae11-b3748e73dac9.png)

The above is the example of how the Data Integrity is provided by the hashing but there is an issue with the above implementation.

![image](https://user-images.githubusercontent.com/69865283/188300369-c3234bf9-379b-418d-8e61-19fa2069da65.png)

#### Message Authentication Code - MAC

![image](https://user-images.githubusercontent.com/69865283/188300406-7be3a379-8611-4f35-b926-6afcc8983771.png)

![image](https://user-images.githubusercontent.com/69865283/188300422-053ac45b-99cd-4260-8f46-2e5ab711c1c4.png)

##### HMAC

![image](https://user-images.githubusercontent.com/69865283/188300448-3daa005c-936b-4d7d-ad4e-7ae43c3d3e64.png)


**In HMAC, hash is created by combining the message and the secret key (only the sender and the receiver knows that key) and sending messgae along with the hash. Now the Receiver, receives the message and combines it with the key and produces the Hash and evaluates with the received hash. If same then the message is authenticated(since only the sender and reciever has that key) and data integrity(data is not modified). If the Man in the Middle, tries to remove the msg and hash, and replaces that with his own malicious msg with the legit hash of that malicious msg, the receiver will receive the msg and tries to calculate the hash with the msg and key. Obivously the hash result will be different from the received hash, since the key is added to that msg while calculating the hash.**

![image](https://user-images.githubusercontent.com/69865283/188300134-99e9973e-5bc8-42d8-a655-3dc985b01f94.png)

![image](https://user-images.githubusercontent.com/69865283/188300326-ddd6fb16-10a6-4197-a79c-be477a196c27.png)


![image](https://user-images.githubusercontent.com/69865283/188298557-f00402b1-11ec-4acd-8693-5915d0fe0a2a.png)


### Encryption

![image](https://user-images.githubusercontent.com/69865283/188300709-50c8f3e4-e368-47c6-a544-473b133b5dfe.png)

**If the sender, uses the Simple encryption and tries to send the same msg to all others, then the receiver can intercept others msgs sent from the same sender, since the sender uses same encryption to all**


![image](https://user-images.githubusercontent.com/69865283/188300923-abc995b8-fb0d-43f6-9fd6-3368544097ad.png)

To avoid this, we could use different encryption method for different receivers so that the one receiver not able to read the other receivers msg from the same sender.

![image](https://user-images.githubusercontent.com/69865283/188301004-d8f021a2-c3fc-42e0-a101-2adc581b7823.png)

**But, this solution doesn't scale and not secure**

![image](https://user-images.githubusercontent.com/69865283/188300819-587766ea-7dd8-42fc-98c2-b6338d1367e7.png)

![image](https://user-images.githubusercontent.com/69865283/188301123-5a5a6f48-3615-4136-8994-7c817a254cbb.png)

![image](https://user-images.githubusercontent.com/69865283/188301201-85ca792e-bf32-40d2-9e64-3f6965a0c2c7.png)

#### Symmetric

![image](https://user-images.githubusercontent.com/69865283/188301424-6a0c1fe8-d9d1-4e5c-83cf-3981b8980718.png)

#### Asymmetric

![image](https://user-images.githubusercontent.com/69865283/188301378-9e4fe635-a9be-402e-a22f-b23cfa7a732c.png)

In Asymmetric, vice versa is possible. Key one can encrypt or decrypt. 

One key can encrypt, the other key will decrypt. 

But the encryption and decryption doesnot happens with the same key.

![image](https://user-images.githubusercontent.com/69865283/188301499-a5b2ecce-1e3b-4630-ae92-236e6d944b38.png)

![image](https://user-images.githubusercontent.com/69865283/188301678-4f5c75f4-0117-4895-8208-27bdd1e82032.png)

## 

![image](https://user-images.githubusercontent.com/69865283/188172128-49dde4cf-66c7-4dc0-b067-9335357a4f0d.png)

![image](https://user-images.githubusercontent.com/69865283/188293310-61b70d92-4685-46cf-9677-37ca5e57b411.png)

**SSL/TLS can also protect other data transfer.**

* SSL VPN 

![image](https://user-images.githubusercontent.com/69865283/188293424-30fd8288-824c-4853-b1f8-fb9c5aaabba0.png)


![image](https://user-images.githubusercontent.com/69865283/188293538-7e4e7c66-3643-4a74-ac6d-3e84c6377228.png)

![image](https://user-images.githubusercontent.com/69865283/188293575-7cd2508a-47e0-48c3-a4a3-83b1ff78e843.png)

![image](https://user-images.githubusercontent.com/69865283/188293583-a436ee97-5271-4e86-a0bd-071b3240f665.png)


![image](https://user-images.githubusercontent.com/69865283/188293603-60837261-69ba-4d3c-8d5e-960469e0f941.png)


### Anti-Replay

Since the Man in the Middle, is not able to **read** and **modify** the HTTPS data. But he could duplicate(copy) the packet and sent to the wire again. By doing so, if the duplicated packet is the Bank transaction then it may be repeated multiple times. To avoid that **Anti-Replay** is used.

* Anti-Replay provides with the builtin Sequence number. So that when the receiver notices the duplicate Seq number it will just ignores that.

* The Sequence number is also encrypted and hashed.

![image](https://user-images.githubusercontent.com/69865283/188293977-395b5918-0b84-4e1c-b64d-d2fd73c73347.png)

### Non-Repudiation

**Non-repudiation** is the assurance that someone cannot deny the validity of something. Non-repudiation is a legal concept that is widely used in information security and refers to a service, **which provides proof of the origin of data and the integrity of the data**. In other words, non-repudiation makes it **very difficult to successfully deny who/where a message came from as well as the authenticity and integrity of that message**.

![image](https://user-images.githubusercontent.com/69865283/188294039-31baecb9-82bb-4bce-ab14-b952ce411d4f.png)


### Key Players

![image](https://user-images.githubusercontent.com/69865283/188294629-1146fd61-f2d2-4326-bae5-94cc1f8534ee.png)


* Server will always be authenticated by its certificate.

* But the Client is rarely authenticated with its Certificate, but is authenticated by the username, password authentication.

**When the Client and the Server both authenticated with the Certificate then its called Mutual SSL Authentication**

![image](https://user-images.githubusercontent.com/69865283/188294215-ee10a96c-28be-4fbf-9089-d5fa2dc0884a.png)


![image](https://user-images.githubusercontent.com/69865283/188294527-f48cf77c-d4ba-4413-837e-2e878df7e246.png)

### Hashing

![image](https://user-images.githubusercontent.com/69865283/188294698-e3731723-22cc-4317-96e2-9529bff93a03.png)

![image](https://user-images.githubusercontent.com/69865283/188294714-17dd98f1-0361-4498-8dc1-6615312bc8e9.png)

***Note** The Hashing algorithm used in the above example is only for understanding purpose, also its not even an Hasing algorithm.

![image](https://user-images.githubusercontent.com/69865283/188294790-8cde04a4-b49e-4d74-8453-71d92227ca91.png)

[Hashing in Ubuntu](https://github.com/LogeshVel/Bash-ShellScripting/wiki/Advanced#hashing)

#### Collisions

![image](https://user-images.githubusercontent.com/69865283/188297965-2ce52268-f6f6-4365-bd00-0e39a3b400f4.png)

**Below is the example demonstrates with the help of imaginary hashing algorithm**

![image](https://user-images.githubusercontent.com/69865283/188298016-3b1e5d8b-ce1b-4541-baa2-cd7d72a72984.png)

![image](https://user-images.githubusercontent.com/69865283/188298144-ac546560-08bd-47dd-b3fb-12930c731c16.png)

### Data Integrity

![image](https://user-images.githubusercontent.com/69865283/188298229-fe62fbd9-9f92-44c0-ae11-b3748e73dac9.png)

The above is the example of how the Data Integrity is provided by the hashing but there is an issue with the above implementation.

![image](https://user-images.githubusercontent.com/69865283/188300369-c3234bf9-379b-418d-8e61-19fa2069da65.png)

#### Message Authentication Code - MAC

![image](https://user-images.githubusercontent.com/69865283/188300406-7be3a379-8611-4f35-b926-6afcc8983771.png)

![image](https://user-images.githubusercontent.com/69865283/188300422-053ac45b-99cd-4260-8f46-2e5ab711c1c4.png)

##### HMAC

![image](https://user-images.githubusercontent.com/69865283/188300448-3daa005c-936b-4d7d-ad4e-7ae43c3d3e64.png)


**In HMAC, hash is created by combining the message and the secret key (only the sender and the receiver knows that key) and sending messgae along with the hash. Now the Receiver, receives the message and combines it with the key and produces the Hash and evaluates with the received hash. If same then the message is authenticated(since only the sender and reciever has that key) and data integrity(data is not modified). If the Man in the Middle, tries to remove the msg and hash, and replaces that with his own malicious msg with the legit hash of that malicious msg, the receiver will receive the msg and tries to calculate the hash with the msg and key. Obivously the hash result will be different from the received hash, since the key is added to that msg while calculating the hash.**

![image](https://user-images.githubusercontent.com/69865283/188300134-99e9973e-5bc8-42d8-a655-3dc985b01f94.png)

![image](https://user-images.githubusercontent.com/69865283/188300326-ddd6fb16-10a6-4197-a79c-be477a196c27.png)


![image](https://user-images.githubusercontent.com/69865283/188298557-f00402b1-11ec-4acd-8693-5915d0fe0a2a.png)


### Encryption

![image](https://user-images.githubusercontent.com/69865283/188300709-50c8f3e4-e368-47c6-a544-473b133b5dfe.png)

**If the sender, uses the Simple encryption and tries to send the same msg to all others, then the receiver can intercept others msgs sent from the same sender, since the sender uses same encryption to all**


![image](https://user-images.githubusercontent.com/69865283/188300923-abc995b8-fb0d-43f6-9fd6-3368544097ad.png)

To avoid this, we could use different encryption method for different receivers so that the one receiver not able to read the other receivers msg from the same sender.

![image](https://user-images.githubusercontent.com/69865283/188301004-d8f021a2-c3fc-42e0-a101-2adc581b7823.png)

**But, this solution doesn't scale and not secure**

![image](https://user-images.githubusercontent.com/69865283/188300819-587766ea-7dd8-42fc-98c2-b6338d1367e7.png)

![image](https://user-images.githubusercontent.com/69865283/188301123-5a5a6f48-3615-4136-8994-7c817a254cbb.png)

![image](https://user-images.githubusercontent.com/69865283/188301201-85ca792e-bf32-40d2-9e64-3f6965a0c2c7.png)

#### Symmetric

![image](https://user-images.githubusercontent.com/69865283/188301424-6a0c1fe8-d9d1-4e5c-83cf-3981b8980718.png)

#### Asymmetric

![image](https://user-images.githubusercontent.com/69865283/188301378-9e4fe635-a9be-402e-a22f-b23cfa7a732c.png)

In Asymmetric, vice versa is possible. Key one can encrypt or decrypt. 

One key can encrypt, the other key will decrypt. 

But the encryption and decryption doesnot happens with the same key.

![image](https://user-images.githubusercontent.com/69865283/188301499-a5b2ecce-1e3b-4630-ae92-236e6d944b38.png)

![image](https://user-images.githubusercontent.com/69865283/188301678-4f5c75f4-0117-4895-8208-27bdd1e82032.png)

![image](https://user-images.githubusercontent.com/69865283/188302118-5083d59a-9bb3-4899-9b81-3014f4b7e386.png)

