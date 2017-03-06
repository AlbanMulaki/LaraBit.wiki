

### Requirments before begining
> * **VirtualBox 5.x.x**

1. Download and extract environment [http://pragmaticlinux.org/downloads-pragmatic-linux-server-pls/](#)
2. For further installation follow https://pragmaticlinux.org/wiki/index.php/Pragmatic_Linux_Server_PLS
##### Windows Platform
3. Edit hosts file go `C:\Windows\System32\drivers\etc\hosts`
```
 127.0.0.1     larabit.dev
```


#### Configure project
1.Clone source from github.com
```
cd /srv/projects/
sudo git clone https://github.com/AlbanMulaki/LaraBit.git
sudo chmod -R 777 /srv/educationks/storage
composer update
php artisan migrate
php artisan db:seed
```

For credentials about machine and services check [Credential, Services Machine](Services-Machine)

The environment is finished and configured you can start developing and having fun.