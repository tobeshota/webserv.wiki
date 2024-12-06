### セクション: `http`, `server`, `location`, `events`

#### ディレクティブ: 
- `include`
- `worker_processes`
- `worker_connections`
- `listen`
- `server_name`
- `error_page`
- `client_max_body_size`
- `limit_except`
- `autoindex`
- `index`
- `fastcgi_pass`
- `fastcgi_param`
- `add_header`
- `rewrite`
- `return`

#### パラメータ: 
- `/etc/nginx/conf.d/*.conf`（`include`）
- `auto`（`worker_processes`）
- `1024`（`worker_connections`）
- `80`, `443 ssl`（`listen`）
- `example.com`（`server_name`）
- `/404.html`（`error_page`）
- `10M`（`client_max_body_size`）
- `GET POST DELETE`（`limit_except`）
- `on`, `off`（`autoindex`）
- `index.html index.htm`（`index`）
- `unix:/var/run/php/php7.4-fpm.sock`（`fastcgi_pass`）
- `SCRIPT_FILENAME $document_root$fastcgi_script_name`（`fastcgi_param`）
- `session_id=$cookie_session_id; Path=/; HttpOnly`（`add_header`）
- `301`, `permanent`（`rewrite`, `return`）