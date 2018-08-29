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

1. You have static public IP

Then you need your proxy to request client certificate for `/api/auth/id` path, add it to the certificate to the `X-SSL-Client-Cert` header pass the request downstream.

2. You have dynamic public IP (you're in the cloud or something)
