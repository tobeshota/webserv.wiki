| セクション | ディレクティブ | パラメータ | 要否　 | 必要な理由 |
|------------|----------------|------------|------|------------|
| http | worker_processes | auto; | 任意 | サーバの並列処理数を設定するため |
| http | proxy_request_buffering | on; | 必須 | チャンクリクエストをサーバーでアンチャンクするため |
| http | upstream | 任意のupstreamブロック名 | 必須 | 負荷分散を実装するため |
| http | add_header | Cache-control "no-store"; | 任意 | Cache-control，Set-Cookie等を指定するため |
| http | sendfile | on; | 必須 | ファイル転送のパフォーマンスを最適化するため |
| http | keepalive_timeout | 65; | 必須 | サーバが永久にハングしないようにするため |
| http | gzip | on; | 任意 | 帯域幅を節約し、レスポンス速度を向上させるため |
| http | gzip_types | text/plain text/css application/json application/javascript; | 任意 | Gzipで圧縮するMIMEタイプを指定するため |
| http | error_log | file [_level_]; | 任意 | エラーのロギングのため |
| http | access_log | path; | 任意 | リクエストのロギングのため |
| http | allow | address; | 任意 | 不正アクセス防止のため |
| http | deny | address; | 任意 | 不正アクセス防止のため |
| events | worker_connections | 1024; | 必須 | 同時接続数の上限を設定するため |
| server | listen | 80; | 必須 | HTTP通信のポートを指定するため |
| server | listen | 443 ssl; | 必須 | HTTPS通信を有効化するため |
| server | server_name | localhost; | 必須 | サーバ名を設定し、適切なリクエストを処理するため |
| server | root | /path/to/frontend; | 必須 | 静的ファイルの提供元を指定するため |
| server | error_page | 404 /404.html; | 必須 | ステータスコードに対してエラーページを明示するため |
| server | return | 301 https://$host$request_uri; | 必須 | リダイレクトを行うため |
| server | client_max_body_size | 10M; | 必須 | DoS攻撃対策のため |
| server | index | index.html; | 必須 | デフォルトで提供するファイルを指定するため |
| server | autoindex | on; | 必須 | ディレクトリリスニングを行うため |
| server | ssl_certificate | /path/to/ssl/certificate.crt; | 必須 | HTTPS通信のSSL証明書を設定するため |
| server | ssl_certificate_key | /path/to/ssl/private.key; | 必須 | SSL証明書の秘密鍵を指定するため |
| server | ssl_protocols | TLSv1.2 TLSv1.3; | 必須 | 使用するTLSプロトコルを指定するため |
| server | ssl_ciphers | HIGH:!aNULL:!MD5; | 必須 | 安全な暗号化スイートを指定するため |
| server | error_log | file [_level_]; | 任意 | エラーのロギングのため |
| server | access_log | path; | 任意 | リクエストのロギングのため |
| server | allow | address; | 任意 | 不正アクセス防止のため |
| server | deny | address; | 任意 | 不正アクセス防止のため |
| location / | proxy_pass | URL | 必須 | 負荷分散を実装するため |
| location / | alias | /path/to/alias; | 任意 | URIの不透明性を上げるため |
| location / | limit_except | GET POST DELETE; | 必須 | URI毎に不正なメソッドを無効化するため |
| location / | root | /path/to/frontend; | 必須 | 静的ファイルの提供元を設定するため |
| location / | index | index.html; | 必須 | 静的コンテンツのデフォルトページを指定するため |
| location / | client_max_body_size | 10M; | 必須 | DoS攻撃対策のため |
| location / | autoindex | on; | 必須 | ディレクトリリスニングを行うため |
| location / | proxy_request_buffering | on; | 必須 | チャンクリクエストをサーバーでアンチャンクするため |
| location / | error_log | file [_level_]; | 任意 | エラーのロギングのため |
| location | allow | address; | 任意 | 不正アクセス防止のため |
| location | deny | address; | 任意 | 不正アクセス防止のため |
| location /ws/ | proxy_pass | http://backend:3000; | 必須 | WebSocket通信をバックエンドにプロキシするため |
| location /ws/ | proxy_http_version | 1.1; | 必須 | WebSocket通信にHTTP/1.1を使用するため |
| location /ws/ | proxy_set_header | Upgrade $http_upgrade; | 必須 | WebSocket通信プロトコルのアップグレードを設定するため |
| location /ws/ | proxy_set_header | Connection "upgrade"; | 必須 | WebSocket通信を有効化するため |
| location /api/ | proxy_pass | http://backend:3000; | 必須 | APIリクエストをバックエンドにプロキシするため |
| location /api/ | proxy_set_header | Host $host; | 必須 | バックエンドに元のホスト情報を伝えるため |
| location /api/ | proxy_set_header | X-Real-IP $remote_addr; | 必須 | クライアントのIPアドレスをバックエンドに伝えるため |
| location /api/ | proxy_set_header | X-Forwarded-For $proxy_add_x_forwarded_for; | 必須 | リクエストの元となるIPアドレスを伝えるため |
| location /api/ | proxy_set_header | X-Forwarded-Proto $scheme; | 必須 | 使用中のプロトコル（HTTP/HTTPS）を伝えるため |
| すべて | # | なし | 任意 | コメントアウトはあると便利だから | 