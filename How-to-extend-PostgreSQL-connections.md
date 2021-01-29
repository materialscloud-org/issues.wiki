On db / dev-db:

```shell
sudo vim /etc/postgresql/10/main/postgresql.conf
```

Increase connection limit to XXX.

On aiida-dev / dev-aiida-dev:

```shell
sudo service apache2 restart
sudo service docker restart
```