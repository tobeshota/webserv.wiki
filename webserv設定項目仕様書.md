| ディレクティブ | パラメータ | 必要な理由 |
|------------|-------------|------------|
| add_header | Set-Cookie; | Set-Cookieを指定するため |
| keepalive_timeout | 65; | 通信時間の最適化のため |
| expires | 1h; | キャッシュの有効期限を設定するため |
| error_log | file [_level_]; | エラーのロギングのため |
| access_log | path; | リクエストのロギングのため |
| worker_connections | 1024; | 同時接続数の上限を設定するため |
| send_timeout | 60s; | レスポンスのタイムアウトを設定するため |
| receive_timeout | 60s; | リクエストのタイムアウトを設定するため |
| listen | 80; | HTTP通信のポートを指定するため |
| server_name | localhost; | サーバ名を設定し、適切なリクエストを処理するため |
| root | /path/to/frontend; | 静的ファイルの提供元を指定するため |
| error_page | 404 /404.html; | ステータスコードに対してエラーページを明示するため |
| return | 301 https://$host$request_uri; | リダイレクトを行うため |
| client_max_body_size | 10M; | DoS攻撃対策のため |
| index | index.html; | デフォルトで提供するファイルを指定するため |
| autoindex | on; | ディレクトリリスニングを行うため |
| ssl_certificate | /path/to/ssl/certificate.crt; | HTTPS通信のSSL証明書を設定するため |
| ssl_certificate_key | /path/to/ssl/private.key; | SSL証明書の秘密鍵を指定するため |
| ssl_protocols | TLSv1.2 TLSv1.3; | 使用するTLSプロトコルを指定するため |
| ssl_ciphers | HIGH:!aNULL:!MD5; | 安全な暗号化スイートを指定するため |
| upstream | 任意のupstreamブロック名 | 負荷分散を実装するため |
| proxy_pass | URL; | 負荷分散を実装するため |
| proxy_set_header | Upgrade $http_upgrade; | WebSocket通信プロトコルのアップグレードを設定するため |
| proxy_read_timeout | 60s; | リクエストのタイムアウトを設定するため |
| proxy_send_timeout | 60s; | レスポンスのタイムアウトを設定するため |
| alias | /path/to/alias; | URIの不透明性を上げるため |
| limit_except | GET POST DELETE; | URI毎に不正なメソッドを無効化するため |
| # | コメントアウトする文字列 | 保守性と可読性を上げるため |