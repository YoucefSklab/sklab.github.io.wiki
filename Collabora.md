# Collabora

[Source](https://www.linuxbabe.com/cloud-storage/integrate-collabora-online-server-nextcloud-ubuntu)

```
sudo docker run -t -d -p 127.0.0.1:9980:9980 -e "domain=cloud\\.ummisco\\.fr" --restart always --cap-add MKNOD collabora/code
```

* With password: 

```
sudo docker run -t -d -p 127.0.0.1:9980:9980 -e "domain=cloud\\.ummisco\\.fr" -e "username=ysklab" -e "password=Jo@11061984"  --restart always --cap-add MKNOD collabora/code
```

`--o:admin_console.username=ysklab --o:admin_console.password=Jo@11061984`

 

* The image number :

`bbf478351161304b4072ea6a8fe97b4a650425bce092ce7e409ce41b0ddff39b`

```
cd /etc/nginx/sites-enabled/
```

```
ln -s ../sites-available/collabora.conf collabora.ummisco.fr.conf
```

* install wopi application in nextcloud
* In office online app, put the URL

`https://collabora.ummisco.fr:443`




