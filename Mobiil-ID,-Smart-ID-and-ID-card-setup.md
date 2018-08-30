# WORK IN PROGRESS!

# Mobiil-ID

## Production

Requirements:
* Contract with SK to DigiDocService - https://www.sk.ee/en/services/validity-confirmation-services/?service/validity_confirmation
* STATIC IP

## Testing / Development

# Smart-ID

# ID-card

2 different setups depending if:

* You have static public IP
* You have dynamic public IP (you're in the cloud or something)

## You have static public IP

You need:

* Proxy to request client certificate for `POST /api/auth/id`, which means you have to configure the SK root certificate bundle.
* Proxy to write the certificate to `X-SSL-Client-Cert` request header
* Proxy to pass the request downstream

Example for on Nginx configuration

* Create the SK EID certificate bundle
```
wget https://sk.ee/upload/files/EE_Certification_Centre_Root_CA.pem.crt                                      
wget https://sk.ee/upload/files/ESTEID-SK_2011.pem.crt
wget https://sk.ee/upload/files/ESTEID-SK_2015.pem.crt
cat EE_Certification_Centre_Root_CA.pem.crt ESTEID-SK_2011.pem.crt ESTEID-SK_2011.pem.crt > esteid_bundle.crt
```
* Nginx configuration to for client certificate


More reading:

* Server configuration manual from SK - https://www.id.ee/index.php?id=35753
* Server configuration manual for Apache (EST) - https://wiki.itcollege.ee/index.php/ID_kaardiga_autentimine_Apache2_veebiserveriga

## You have dynamic public IP (you're in the cloud or something)

You need:

* A server, that has static IP. SK contract requires it to use their DigiDocService, there is no way out of it.
* You can either deploy whole app there OR just a micro service that does the client certificate authentication for you - https://github.com/citizenos/id-auth
* Configure `citizenos-api` to use that service:
```
  "services": {
    "idCard": {
      "serviceUrl": "https://dev.id.citizenos.com:3002/info",
      "apiKey": "APIKEYFORMASSES"
    }
  }
```
