**Webserv** is a web server that supports HTTP/HTTPS communication.

### Purpose of Development
It is to learn about the functionality and architecture of web servers.

### Functional Requirements
Webserv fulfills the key functional requirements of _nginx_:
- Support for HTTP request methods: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`, `CONNECT`, `PATCH`
- Delivery of static files and execution of CGI scripts
- Return of appropriate HTTP status codes
- SSL/TLS encryption
- Provision of default error pages
- Session management using cookies
- Directory listing
- Proxy functionality
- Caching

```Example Configuration
+-----------+        HTTPS/HTTP        +-----------+      HTTP       +-----------+
|  Client   | <----------------------> |  Webserv  | <-------------> |  Backend  |
+-----------+                          +-----------+                 +-----------+
   Browser                         Web Server/Proxy Server              Backend
```

### Non-functional Requirements
Webserv fulfills the key non-functional requirements of _nginx_:
- Support for a high number of simultaneous connections using non-blocking I/O
- Prevention of indefinite hanging through timeout mechanisms
- Compatibility with the latest version of Google Chrome