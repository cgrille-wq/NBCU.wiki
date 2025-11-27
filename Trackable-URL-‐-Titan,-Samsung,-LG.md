Flujo de trackable URL TITAN

1- curl en CERT para simular el mail que se le envía al usuario

SAMSUNG

https://toolboxdigital.atlassian.net/wiki/spaces/EXP/pages/4603969538/Instalaci+n+de+una+aplicaci+n+.wgt+en+televisor+Samsung+con+Tizen+OS

2- CURL de Samsung, titan y LG
   2.1 - CERT

curl --location 'https://tbx-crm-id-proxy-cert.tbxapis.com/v1/device/nbcu/accedo/activationEmail' \
--header 'Authorization: aa5ea5a6c6ab466f9ba7c56dbbb5cffc' \
--header 'Content-Type: application/json' \
--data-raw '{
  "email": "test@test.com",
  "deviceId": "1111298059",
  "country": "BR",
  "origin": "titan"
}'

    2.2 - PROD

curl --location 'https://tbx-crm-id-proxy.tbxapis.com/v1/device/nbcu/accedo/activationEmail' \
--header 'Authorization: af496470e9044e5ca95ba0db6766ee93' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "tongs_lone_0b+apr28_trackable_iphone@icloud.com",
    "deviceId": "tracking_test_unique_uat_00",
    "country": "MX",
    "origin": "lg"
  }'


