1. yum install -y openssl mod_ssl
2. cp /etc/gitlab/gitlab.rb /etc/gitlab/gitlab.rb.old 
3. mkdir /etc/gitlab/ssl
4. openssl genrsa -out abc.key 2048
5. openssl req -new -key abc.key -out abc.csr
6. openssl x509 -req -days 365 -in abc.csr -signkey abc.key -out abc.crt
7. cp abc.key abc.crt /etc/gitlab/ssl
8. vim /etc/gitlab/gitlab.rb
 
look for nginx and edit the following lines in the file:

nginx['enable'] = true

nginx['client_max_body_size'] = '250m'

nginx['redirect_http_to_https'] = true

nginx['redirect_http_to_https_port'] = 80

nginx['ssl_client_certificate'] = "/etc/gitlab/ssl/abc.crt"

nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/abc.key

external_url http://ipadress or dns name --- >this is a must , otherwise it will not work. And it means the ip to reach the server from the LAN.

9. gitlab-ctl reconfigure


* IN case you are working with GitLab Runners for automation you need to reregister them and configure them to work with SSL by creating a PEM file and implement it:
1. openssl x509 -in cert.crt -out cert.pem -outform PEM
2. cp cert.pem /etc/gitlab/ssl
3. gitlab-runner register --tls-ca-file="/etc/gitlab/ssl/cert.pem"
4. git config --system http.sslCAInfo /etc/gitlab/ssl/cert.crt
