セクション | ディレクティブ | パラメータ
-- | -- | --
http | worker_processes | auto;
http | proxy_request_buffering | on;
http | add_header | Set-Cookie "name=value";
events | worker_connections | 1024;
server | listen | 80 default_server;
server | listen | 443 ssl;
server | server_name | example.com;
server | root | /var/www/html;
server | error_page | 404 /404.html;
server | return | 301 https://$host$request_uri;
server | client_max_body_size | 10M;
server | keepalive_timeout | 65;
server | index | index.html index.htm;
server | autoindex | on;
location | alias | /path/to/alias;
location | limit_except | GET POST DELETE;
location | client_max_body_size | 10M;
location | autoindex | on;
location | proxy_request_buffering | on;
location | add_header | Set-Cookie "name=value";