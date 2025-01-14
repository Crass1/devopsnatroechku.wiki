$SERVER=harbor
openssl req -newkey rsa:4096 -nodes -sha256 -keyout ca.key -x509 -days 3650 -out ca.crt
openssl req -newkey rsa:4096 -nodes -sha256 -keyout $SERVER -out $SERVER
echo "subjectAltName = IP:$SERVER" > ./extfile.cnf
openssl x509 -req -days 3650 -in $SERVER -CA ca.crt -CAkey ca.key -CAcreateserial -extfile extfile.cnf -out $SERVER
openssl req -new -x509 -text -key ca.key -out ca.cert
sudo mkdir -p /etc/docker/certs.d/$SERVER
sudo cp *.crt *.key *.cert /etc/docker/certs.d/$SERVER
sudo cp ca.crt /usr/local/share/ca-certificate/ca.crt
sudo update-ca-certificates
sudo systemctl restart docker.service



$SERVER=harbor