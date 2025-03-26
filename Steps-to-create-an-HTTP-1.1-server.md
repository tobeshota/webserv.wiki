This is a summary of the steps we took to create an HTTP/1.1 server.

* [Preliminary research](#preliminary-research)
* [Requirements Specification](#requirements-specification)
* [Design](#design)

### Preliminary research
HTTPサーバとは，**HTTPという通信規約**に則った上で，**ソケット**を用いて，クライアントからの入力（HTTPリクエスト）に対して出力（HTTPレスポンス）を行う機能またはこれを提供するコンピュータのことです．
私たちの旅は，HTTPとは単なる入出力の形式を定めたものに過ぎないことを理解することから始まりました．

| | steps | reference |
|-----|-----|-----|
|1|webとはなにかについての理解を深める|[『Webを支える技術 -HTTP、URI、HTML、そしてREST』](https://www.amazon.co.jp/Webを支える技術-HTTP、URI、HTML、そしてREST-WEB-PRESS-plus/dp/4774142042)|
|2|ソケットを用いた入出力に慣れる|🔍「echoサーバ C言語」|
|3|HTTPという通信規約についての理解を深める|[渋川よしき(2024)．『Real World HTTP 第3版 ミニ版: 歴史とコードに学ぶインターネットとウェブ技術』．オライリージャパン](https://www.oreilly.co.jp/books/9784814400836/)|

### Requirements Specification
ここでは，「どんなHTTP/1.1サーバを作るか」を決めます．
私たちはこれをnginxが提供する機能を参考に決めました．
nginxはHTTP/1.1準拠のwebサーバであるからです．

nginxでは，実行時に引数として受け取る設定ファイルの項目に則って，クライアントからの入力に対して何を返すかを決定します．

よって，「どんなHTTP/1.1サーバを作るか」という問いは「[nginxで設定できる項目](https://nginx.org/en/docs/dirindex.html)のうち，どれをサポートするか」に還元されます．

チームメンバーとの議論の末，次のようにまとめました．
| title | overview |
|-----|-----|
|[Requirements Specification](https://github.com/tobeshota/webserv/wiki/Requirements-Specification)|私たちのHTTP/1.1サーバで実現したい機能・非機能です|
|[Corresponding setting item](https://github.com/tobeshota/webserv/wiki/Corresponding-setting-item)|[Requirements Specification](https://github.com/tobeshota/webserv/wiki/Requirements-Specification)を実現するためにサポートするnginxの設定項目です．|

（余談ですが，本当は**TLSハンドシェイク**と**プロキシ**の機能を追加したかったんです．なぜなら，これが実装できれば多くのwebアプリケーションのサーバにwebservが使えるからです．しかし，それをする時間はなかった…）


### Design
[Emiller’s Guide To Nginx Module Development](https://www.evanmiller.org/nginx-modules-guide.html#configuration-structs)によると，nginxは[Chain of Responsibility](https://refactoring.guru/ja/design-patterns/chain-of-responsibility)の原則に則っています．

> If the handler does not produce an error, the filters are called. Multiple filters can hook into each location, so that (for example) a response can be compressed and then chunked. The order of their execution is determined at compile-time. Filters have the classic "CHAIN OF RESPONSIBILITY" design pattern: one filter is called, does its work, and then calls the next filter, until the final filter is called, and Nginx finishes up the response.

`webserv`もこれを踏襲し，次の設計図を書きました:
* [Architecture diagram](https://github.com/tobeshota/webserv/wiki/Architecture-diagram)
