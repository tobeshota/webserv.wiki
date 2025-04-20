### Purpose of Development
It is to learn about the functionality and architecture of HTTP1.1 servers.

### Functional Requirements
_webserv_ fulfills the key functional requirements of [nginx](https://nginx.org/):
- Support for HTTP request methods: `GET`, `POST`, `DELETE`
- Serve a static website
- Enable or disable directory listing
- Define an HTTP redirect
- Define a list of accepted HTTP methods
- Execution of CGI scripts (Python or Shell scripts only)

```Example Configuration
+-----------+         HTTP/1.1         +-----------+
|  Client   | <----------------------> |  webserv  |
+-----------+                          +-----------+
   Browser                               Web Server
```

### Non-functional Requirements
_webserv_ fulfills the key non-functional requirements of _nginx_:
- Support for a high number of simultaneous connections using non-blocking I/O
- Prevention of indefinite hanging through timeout mechanisms
- Compatibility with the latest version of Google Chrome
- The branch coverage of unit tests must be at least 42%