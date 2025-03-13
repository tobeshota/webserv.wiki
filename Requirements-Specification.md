### Purpose of Development
It is to learn about the functionality and architecture of web servers.

### Functional Requirements
webserv fulfills the key functional requirements of _nginx_:
- Support for HTTP request methods: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`, `CONNECT`, `PATCH`
- SSL/TLS encryption
- Serve a static website
- Execution of CGI scripts
- Session management using cookies
- Proxy functionality
- Caching

```Example Configuration
+-----------+        HTTPS/HTTP        +-----------+      HTTP       +-----------+
|  Client   | <----------------------> |  webserv  | <-------------> |  Backend  |
+-----------+                          +-----------+                 +-----------+
   Browser                         Web Server/Proxy Server              Backend
```

### Non-functional Requirements
webserv fulfills the key non-functional requirements of _nginx_:
- Support for a high number of simultaneous connections using non-blocking I/O
- Prevention of indefinite hanging through timeout mechanisms
- Compatibility with the latest version of Google Chrome
- The branch coverage of unit tests must be at least 50%