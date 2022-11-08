Generate certificate authority key:\
_openssl genrsa -des3 -out ca.key 4096_

Generate certificate authority certificate:\
openssl req -x509 -new -nodes -key ca.key -sha256 -days 10950 -out ca.pem -subj "/C=CC/ST=CITY/L=CITY/O=My Comapany/OU=Cyber _Security Unit/CN=Unit Title"_

Check the certificate:\
_openssl x509 -in ca.pem -text -noout_