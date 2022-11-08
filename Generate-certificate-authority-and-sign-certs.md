**Generate certificate authority key:**\
_openssl genrsa -des3 -out hcv-ca.key 4096_

**Generate certificate authority certificate:**\
openssl req -x509 -new -nodes -key hcv-ca.key -sha256 -days 10950 -out hcv-ca.pem -subj "/C=CC/ST=CITY/L=CITY/O=My Comapany/OU=Cyber _Security Unit/CN=Company SOC"_

**Check the certificate:**\
_openssl x509 -in hcv-ca.pem -text -noout_

**Generate the key and CSR for the service to be singed by the CA:**\
_openssl req -new -nodes -newkey rsa:4096 -keyout hcv.key -out hcv.csr -batch -config req.cnf_

**Contents of req.cnf:**\
_C = XX_\
_ST = XX_\
_L = CITY_\
_O = Company Name_\
_OU = Unit Name_\
_CN = Company SOC_\
_[v3_req]_\
_keyUsage = keyEncipherment, dataEncipherment_\
_extendedKeyUsage = serverAuth_\
_subjectAltName = @alt_names_\
_[alt_names]_\
_DNS.1 = hcv.company.com_\
_DNS.2 = hcv1.company.com_\
_DNS.3 = hcv2.company.com_\
_DNS.4 = hcv3.company.com_\
_DNS.5 = localhost_\
_IP.1 = 127.0.0.1_\
_IP.2 = 172.xx.xx.6_\
_IP.3 = 172.xx.xx.7_\
_IP.4 = 172.xx.xx.8_\
_IP.5 = 172.xx.xx.9_\

**Sign the CSR with the certificate signing authority:**\
_openssl x509 -req -in hcv.csr -CA hcv-ca.pem -CAkey hcv-ca.key -CAcreateserial -out hcv.crt -days 3650 -sha256 -extfile req.cnf_ 


