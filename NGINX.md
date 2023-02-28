Nginx is a web server that can also be used as a reverse proxy, load balancer, mail proxy and HTTP cache. 

## Installer NGINX
- [https://www.it-connect.fr/debian-comment-installer-nginx-en-tant-que-serveur-web/](https://www.it-connect.fr/debian-comment-installer-nginx-en-tant-que-serveur-web/)

- [https://spinupwp.com/hosting-wordpress-yourself-nginx-php-mysql/](https://spinupwp.com/hosting-wordpress-yourself-nginx-php-mysql/)


First, update the package lists:
```sudo apt update -y```

Then install Nginx:
```sudo apt install nginx -y```

Once complete, you can confirm that Nginx has been installed with the following command:
```sudo nginx -v```


The Nginx configuration file, which can be found at ```/etc/nginx/nginx.conf```
