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
  * EX: *.fakecorp.org can be used for europe.fakecorp.org , canada.fakecorp.org , chaina.fakecorp.org etc.. 







      






  
  


 