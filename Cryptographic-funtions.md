The cryptographic functions ease the day-to-day working with certificates and encryption or decryption of text.
# Read-Certificate
## Purpose
The function reads a X509-certificate with its public key from a file.

## Parameter

| Parameter | Type | Remark |
|-----------|------|--------|
|FilePath|String|Path to the certificate|
|Base64Certificate |String|Base64 encoded certificate|

## Return value
X509Certificate2 ([System.Security.Cryptography.X509Certificates.X509Certificate2](https://learn.microsoft.com/de-de/dotnet/api/system.security.cryptography.x509certificates.x509certificate2))

## Example 1
`$cert=Read-Certificate -FilePath './publicKey.cer'`

## Example 2
`$cert=Read-Certificate -Base64Certificate $Base64cert`

# Export-CertificateEx
## Purpose
The function exports a X509-certificate base64-encoded to a file and returns it as a base64-encoded string.

## Parameter

| Parameter | Type | Remark |
|-----------|------|--------|
|Certificate|X509Certificate2|Certificate to export|
|FilePath|String|optional Path to a file|
|Format|EnumCertificateFormatType|optional,currently only 'base64' is supported|

## Return value
String ([System.String](https://learn.microsoft.com/dotnet/api/system.string))

## Example 1
`$Base64String=Export-CertificateEx -Certificate $myCert -FilePath './mycert.pem'` -Format:Base64

## Example 2
`$Base64String=Export-CertificateEx -Certificate $myCert -Format:Base64




# ConvertTo-EncryptedText
## Purpose
The function encrypts a clear text into an encrypted text using the public key of a X509-certificate. The encrypted text is BASE64-encoded.

## Parameter
| Parameter | Type | Remark |
|-----------|------|--------|
|ClearText|String|String to be encrypted|
|Certificate |X509Certificate2 |Certificate for encryption|

## Return value
String ([System.String](https://learn.microsoft.com/de-de/dotnet/api/system.string))

## Example
**Note:** First you may want to [create  a self signed certificate](https://learn.microsoft.com/en-us/powershell/module/pki/new-selfsignedcertificate) and [export it](https://learn.microsoft.com/en-us/powershell/module/pki/export-certificate) to `<./publicKey.cer>`.
```
$cert=Read-Certificate -FilePath './publicKey.cer'
$EncryptedText=ConvertTo -ClearText 'Hello World' -Certificate $cert
Write-Host $EncryptedText
```
Output (The output is a only a sample!):
`hPNDxSAO9LKsWP1Vc9S1gMgJGwAokOK/EV7LeVggmbwgAmZXnLcvID+Gsq1tEmLxQn2KZjYdSBqaZLR6TlbMD664+e8Qwuzhhc6HR2pQTl0+maG9DzqJa9imNIs7RhnEjDmZ+/u7TxrwiHrtkxBQSVOMpdmmKk7f5qKWC0Rt+Ov5HVxFztuoH0c50hW5vByUr6sJnhZZ2Ku42ZZobLJRHIbaTbVtLuZ9HMkLyTqUboelJDkI5SWbNNYNN1aJ3mWl2+TXHzOrvUv9oREw0KR/rdE92a8xehqHQqriJb4bH5x/hHcSyrGpO87dyCVAYCNxzZvke2F0yfVfX6K891S2gA==`

# ConvertFrom-EncryptedText
## Purpose
The function decrypts an encrypted text into an clear text using the private key of a X509-certificate. The encrypted text must be BASE64-encoded.
## Parameter
| Parameter | Type | Remark |
|-----------|------|--------|
|EncryptedText|String|Base64 encoded encrypted Text|
|Certificate |X509Certificate2 |Certificate for decryption (must have valid private Key ([HasPrivateKey](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.x509certificates.x509certificate2.hasprivatekey)=$true)|


`ConvertFrom-EncryptedText -ClearText=<Text to be encrypted> -Certificate <X509-Certificate>`

## Example
**The encrypted text and the certificate thumbprint are only examples and will never work in your setup.**
```
$Cert=Get-Item Cert:\CurrentUser\My\A03830B8107B868916833E0FB0D241DDCCF2140F
$ClearText=ConvertFrom-EncryptedText 'hPNDxSAO9LKsWP1Vc9S1gMgJGwAokOK/EV7LeVggmbwgAmZXnLcvID+Gsq1tEmLxQn2KZjYdSBqaZLR6TlbMD664+e8Qwuzhhc6HR2pQTl0+maG9DzqJa9imNIs7RhnEjDmZ+/u7TxrwiHrtkxBQSVOMpdmmKk7f5qKWC0Rt+Ov5HVxFztuoH0c50hW5vByUr6sJnhZZ2Ku42ZZobLJRHIbaTbVtLuZ9HMkLyTqUboelJDkI5SWbNNYNN1aJ3mWl2+TXHzOrvUv9oREw0KR/rdE92a8xehqHQqriJb4bH5x/hHcSyrGpO87dyCVAYCNxzZvke2F0yfVfX6K891S2gA==' -Certificate $Cert
Write-Host $ClearText
```
Output: `Hello World`
