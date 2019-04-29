You need a working default machine. See what machines you have with 
```cmd
docker-machine ls
```
If you have a default machine but it has errors, delete it with
```cmd
docker-machine rm default
```
If you need to create the default machine, and you have VirtualBox, create it with 
```cmd
docker-machine create --driver virtualbox default
```
Then start it with 
```cmd
docker-machine start
```