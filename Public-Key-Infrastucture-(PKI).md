# About
This is a hierarchy of digital security certificates. It manages/governs certificate issuance.
Certificate containts it's identity and public key

## PKI Components

1. Certificate Authority(CA) : Issues,renew,revoke certificates
1. Registration Authurity (RA) : Use to manage certificates like CA. usually creates 1 or 2 RA's and disable the CA to avoid compromising root CA
1. Certificate Revocation List(CRL) : Verification of certificates using serial numbers.
1. Certificate Template : Blueprint used when issuing certificates
1. Certificate : Contains subject name(to whom this is issued either website or user),signature of CA, expiry information,public key

## CA and RA 

There are 2 types 
1. Singe tire : where all certs are created and maintained by one CA
1. multi tire : couple of RA are created below CA and those RA's manage certificates

* They have longer validity perids than other certs.
* They can issue, renew, revoke certs and publish CRL.
* Root CA provides certs to below host.s
* There is a chain of trust from host to the root CA.

## PKI Certificates

* Issued for users, devices, applications
* They can be stored in devices like smartphones & computers, smart cards.
* They can be used for file encryption and for securing network traffic using SSL.

## Contents of PKI Certs

* Version Number
* Serial Number
* CA's digital signature and algorithm used.
* Validity period.
* Subject to which the certificate is issued
* Public key

## Wildcard SSl/TLS Certs

* Can be used for multiple DNS second level domains via subject alternative name
* Certificate is issued to top level domain.
* EX: "*.fakecorp.org" can be used for europe.fakecorp.org , canada.fakecorp.org , chaina.fakecorp.org etc.. 

## Online Certificate Status Protocol (OCSP)
Protocol which is used to validate the certificate.
* Works as follows.
1. Server sends the certificate to the client
1. Client query an OCSP request to CA and CA query it from CRL servers
1. CA send the validity to client

Devices first download the certificate of the server which include public key. It's pinned locally. Key pinning works as trust on first use (TOFU).

## PKI Lifecycle 

1. Certificate request
1. Certificate issuance
1. Certificate usage
1. Certificate revocation
1. Certificate renewal

## How to install CA on Active Directory
[Install CA on windows AD](https://www.manageengine.com/products/active-directory-audit/kb/how-to/how-to-install-ssl-certificates-in-active-directory.html)

## How to install CA on Linux

Can use openssl protocol

1.Install openssl

`apt install openssl `

2.Create a private key for root CA

`openssl genrsa -aes256 -out ca-key.pem 4096`

3.Generate public CA certificate 

`openssl req -new -x509 -sha256 -days 365 -key ca-key.pem -out ca.pem`

## Generate Certs using openssl

1.Create RSA key

`openssl genrsa -out cert-key.pem 4096`


2.Create a Certificate Signing Request (CSR)

`openssl req -new -key cert-key.pem -out cert.csr`

3.Create the Certificate 

`openssl x509 -req -days 365 -in cert.csr -CA ca.pem -CAkey ca-key.pem -out cert.pem`
















  