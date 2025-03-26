webserv supports the following [_nginx_ directives](https://nginx.org/en/docs/dirindex.html):

| Directive | Reasons |
|------------|------------|
| listen | To specify the port |
| server_name | To specify the server name |
| root | To specify where static files are served from |
| error_page | To specify an error page for a status code |
| return | To perform URL redirection |
| index | To specify the default file |
| autoindex | To do directory listening |
| deny | To define a list of accepted HTTP methods |
| # | To improve maintainability and readability |