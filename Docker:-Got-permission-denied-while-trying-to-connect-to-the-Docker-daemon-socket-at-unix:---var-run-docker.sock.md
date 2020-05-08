Check
```
cat /etc/group | grep 'docker'
```
if the user is not there:
```
sudo usermod -a -G docker $USER
```