I faced several issues while setting up PHP-nginx on my MAC machine. I needed PHP-nginx cause I wanted to run OPE on my local machine without using apache (don't ask why?). 

_I plan to move everything inside a Docker container in my lifetime, but for the time being,_

#### 1. fresh install php@7.1

MAC comes with PHP7.1 installed (as of Feb 2019), but its not linked to Homebrew's php. So, need to re-install using Homebrew, this [link](https://stackoverflow.com/questions/49579961/macos-php71-became-php7-1-with-brew) is really helpful. 

#### 2. make changes to config files
Now the config files ie. _php.ini_ and _php-fpm.conf_ will be present in _/usr/local/etc/php/7.1_. Make the required changes in these; I have changed the logs, 
`error_log = /var/log/php-fpm/php7.1-fpm.log` in the _php-fpm.conf_ file. Also, in the file _/usr/local/etc/php/7.1/php-fpm.d/www.conf_ I have added, `listen = unix:/var/run/php/php7.1/php7.1-fpm.sock` or `listen = 127.0.0.1:9001`, depending upon if you want to listen to tcp or unix port.

#### 3. start php-fpm
`brew services restart php@7.1`

#### 4. make changes in the nginx file to reflect these changes

           
      
       server {
         listen          8004 default_server;
         server_name     testing;
         root            /Users/rishabbanerjee/Documents;
         error_log /var/log/nginx/test/error.log;
         access_log /var/log/nginx/test/access.log;

         # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9001 or unix port
         location ~ \.php$ {
             include        fastcgi.conf;
             fastcgi_index  nginxTest-1.php;
             # fastcgi_pass   unix:/var/run/php/php7.1/php7.1-fpm.sock;
             fastcgi_pass   127.0.0.1:9001;
             include        fastcgi_params;
             # fastcgi_pass unix:/run/php/php7.0-fpm.sock;
         }

         location ~ /\.ht {
             deny all;
         }

         # http://localhost:8004/nginx-ondisk-test/
         location /nginx-ondisk-test {
             index   nginxTest-1.php nginxTest-1.html;
         }
     }


