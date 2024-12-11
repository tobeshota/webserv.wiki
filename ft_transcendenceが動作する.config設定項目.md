| セクション  | ディレクティブ                | パラメータ                                                    | 要否　 | 必要な理由                                  |
|------------|-----------------------------|------------------------------------------------------------|------------|------------------------------------------|
| http       | worker_processes           | auto;                                                      | 必須       | サーバの並列処理数を設定するため              |
| http       | sendfile                   | on;                                                        | 必須       | ファイル転送のパフォーマンスを最適化するため      |
| http       | keepalive_timeout          | 65;                                                        | 必須       | サーバが永久にハングしないようにするため          |
| http       | gzip                       | on;                                                        | 任意       | 帯域幅を節約し、レスポンス速度を向上させるため     |
| http       | gzip_types                 | text/plain text/css application/json application/javascript; | 任意       | Gzipで圧縮するMIMEタイプを指定するため         |
| events     | worker_connections         | 1024;                                                      | 必須       | 同時接続数の上限を設定するため                |
| server     | listen                     | 80;                                                        | 必須       | HTTP通信のポートを指定するため               |
| server     | listen                     | 443 ssl;                                                   | 必須       | HTTPS通信を有効化するため                  |
| server     | server_name                | localhost;                                                 | 必須       | サーバ名を設定し、適切なリクエストを処理するため   |
| server     | root                       | /path/to/frontend;                                         | 必須       | 静的ファイルの提供元を指定するため             |
| server     | index                      | index.html;                                                | 必須       | デフォルトで提供するファイルを指定するため         |
| server     | ssl_certificate            | /path/to/ssl/certificate.crt;                              | 必須       | HTTPS通信のSSL証明書を設定するため            |
| server     | ssl_certificate_key        | /path/to/ssl/private.key;                                  | 必須       | SSL証明書の秘密鍵を指定するため               |
| server     | ssl_protocols              | TLSv1.2 TLSv1.3;                                           | 必須       | 使用するTLSプロトコルを指定するため            |
| server     | ssl_ciphers                | HIGH:!aNULL:!MD5;                                          | 必須       | 安全な暗号化スイートを指定するため             |
| location / | root                       | /path/to/frontend;                                         | 必須       | 静的ファイルの提供元を設定するため             |
| location / | index                      | index.html;                                                | 必須       | 静的コンテンツのデフォルトページを指定するため     |
| location /ws/ | proxy_pass              | http://backend:3000;                                       | 必須       | WebSocket通信をバックエンドにプロキシするため     |
| location /ws/ | proxy_http_version      | 1.1;                                                       | 必須       | WebSocket通信にHTTP/1.1を使用するため         |
| location /ws/ | proxy_set_header        | Upgrade $http_upgrade;                                     | 必須       | WebSocket通信プロトコルのアップグレードを設定するため |
| location /ws/ | proxy_set_header        | Connection "upgrade";                                      | 必須       | WebSocket通信を有効化するため                 |
| location /api/ | proxy_pass             | http://backend:3000;                                       | 必須       | APIリクエストをバックエンドにプロキシするため     |
| location /api/ | proxy_set_header       | Host $host;                                                | 必須       | バックエンドに元のホスト情報を伝えるため         |
| location /api/ | proxy_set_header       | X-Real-IP $remote_addr;                                    | 必須       | クライアントのIPアドレスをバックエンドに伝えるため   |
| location /api/ | proxy_set_header       | X-Forwarded-For $proxy_add_x_forwarded_for;                | 必須       | リクエストの元となるIPアドレスを伝えるため       |
| location /api/ | proxy_set_header       | X-Forwarded-Proto $scheme;                                 | 必須       | 使用中のプロトコル（HTTP/HTTPS）を伝えるため    |
