1. yum install -y openssl mod_ssl
2. mkdir /etc/gitlab/ssl
3. openssl genrsa -out abc.key 2048
4. openssl req -new -key abc.key -out abc.csr
5. openssl x509 -req -days 365 -in abc.csr -signkey abc.key -out abc.crt
6. cp abc.key abc.crt /etc/gitlab/ssl
7. vim /etc/gitlab/gitlab.rb
 
look for nginx and edit the following lines in the file:

nginx['enable'] = true

nginx['client_max_body_size'] = '250m'

nginx['redirect_http_to_https'] = true

nginx['redirect_http_to_https_port'] = 80

nginx['ssl_client_certificate'] = "/etc/gitlab/ssl/abc.crt"

nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/abc.key

external_url http://ipadress or dns name --- >this is a must , otherwise it will not work. And it means the ip to reach the server from the LAN.

8. gitlab-ctl reconfigure
