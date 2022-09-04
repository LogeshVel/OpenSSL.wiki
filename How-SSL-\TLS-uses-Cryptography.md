**Here in this page describes the high level view of how SSL/TLS uses the Cryptography.**

_To understand the concept check [here](https://github.com/LogeshVel/OpenSSL/wiki/Basic)_

![image](https://user-images.githubusercontent.com/69865283/188304169-6678a12c-e5a8-425f-801d-60e50aa02b57.png)

`MAC needs Shared symmetric key` which can be achieved by `Asymmetric Encrytpion Key exchange`

![image](https://user-images.githubusercontent.com/69865283/188304496-c1bff076-7a02-4d17-8df9-713dac92d8ed.png)

![image](https://user-images.githubusercontent.com/69865283/188304601-d30f6cf7-4469-4ec5-9bd7-9e40cb2eac42.png)

![image](https://user-images.githubusercontent.com/69865283/188304654-e3a93936-be73-4ab1-9db0-c9e720a1b557.png)

> **The Certificate will say that, whoever owns the correlating private key to this public key(public key will be in the certificate) is definitely blue.com**

![image](https://user-images.githubusercontent.com/69865283/188304726-7a8cddf2-8213-4a3d-aa10-915197482de2.png)

**CA will take care of verifying whether public key is really blue.com's**

![image](https://user-images.githubusercontent.com/69865283/188305209-ab8b8bd8-e67c-4f83-ba44-bde0055e1056.png)

![image](https://user-images.githubusercontent.com/69865283/188305347-236ad45d-df5d-43ee-8352-abcb222ad284.png)

![image](https://user-images.githubusercontent.com/69865283/188305447-1414a454-ddb6-432d-bd2f-8e1208240c7f.png)


