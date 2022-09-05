![image](https://user-images.githubusercontent.com/69865283/188475094-c8d6913e-634c-4215-a62a-bdb954df7372.png)

![image](https://user-images.githubusercontent.com/69865283/188476436-cc5e133b-b814-4db7-a79c-6823c2cde478.png)


# PEM

If passing the certificate file to the command **openssl x509 -in <filename>** doesn't produces any error then it is an PEM format certificate.

If passing the key file to the command **openssl pkey -in <filename>** doesn't produces any error then it is an PEM format key file.

# DER

If passing the certificate file to the command **openssl x509 -in <filename> -inform DER** doesn't produces any error then it is an DER format certificate.

If passing the key file to the command **openssl pkey -in <filename> -inform DER** doesn't produces any error then it is an DER format key file.

# PFX


If passing the certificate file to the command **openssl pkcs12 -in <filename> -nodes** doesn't produces any error then it is an PFX format certificate or certificate and key file.


**PFX files or container files**

* They can contain Certificates chain
* They can contain Certificate and a matching Key


![image](https://user-images.githubusercontent.com/69865283/188478193-f25a6f22-af51-4a30-a6b4-d116000db2b2.png)

![image](https://user-images.githubusercontent.com/69865283/188478380-84031b4d-5d8a-4fd7-8a0e-d6fced7c6c48.png)


***

# File format conversions

For certificate conversions

![image](https://user-images.githubusercontent.com/69865283/188482917-0ebbbfe2-6026-4924-ba3f-241b5fe826f0.png)

For key files conversion just use **pkey** inplace of x509

# limit

We can't convert directly **DER** to **PFX** or vice versa. We can do that by first converting to **PEM**.

![image](https://user-images.githubusercontent.com/69865283/188484312-0e796a5b-9440-43ff-930d-585739864f3e.png)




