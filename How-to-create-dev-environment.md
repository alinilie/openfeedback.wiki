````sh
$ mkdir -p /var/www/openfeedback.local/release /var/www/openfeedback.local/logs
$ git clone [repo-url] /var/www/openfeedback.local/release
$ cd /var/www/openfeedback.local/release
$ composer install
$ vim /etc/nginx/sites-available/openfeedback.local.conf
$ ln -s /etc/nginx/sites-available/openfeedback.local.conf /etc/nginx/sites-enabled/
$ sudo systemctl restart nginx
````
Resources:
- Vagrant box: https://atlas.hashicorp.com/alinilie/boxes/openfeedback
- Nginx config file: 
````
server {
    server_name openfeedback.local www.openfeedback.local;
    root /var/www/openfeedback.local/release/web;

    location / {
        try_files $uri /app.php$is_args$args;
    }
    location ~ ^/(app_dev|config)\.php(/|$) {
        fastcgi_pass unix:/var/run/php-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param  SCRIPT_FILENAME  $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
    }
    # PROD
    location ~ ^/app\.php(/|$) {
        fastcgi_pass unix:/var/run/php-fpm.sock;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param  SCRIPT_FILENAME  $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
        internal;
    }

    error_log /var/www/openfeedback.local/logs/openfeedback_error.log;
    access_log /var/www/openfeedback.local/logs/openfeedback_access.log;
}
````