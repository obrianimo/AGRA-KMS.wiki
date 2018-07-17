Login to AGRA KMS Server
```
ssh -v -i ./agra-keypair.pem ec2-user@ec2-54-234-140-212.compute-1.amazonaws.com
```
Switch to user with sudo access
```
sudo su - ben
```
Add new user (using sudo)
```
sudo adduser _USERNAME_ # example: replace _USERNAME_ with actual user name
sudo adduser sylvester
```
Add user to agra_admin group
```
sudo usermod -a -G _USERNAME_ agra_admin # example: replace _USERNAME_ with actual user name
sudo usermod -a -G agra_admin sylvester
```