This is a summary of the steps we took to create *webserv*: an HTTP/1.1 server.  
NOTE: This is not _the answer_ :)

### Table of contents
* [Preliminary research](#preliminary-research)
* [Requirements Specification](#requirements-specification)
* [Design](#design)
* [Implementation and testing](#Implementation-and-testing)
* [After the Festival](#After-the-Festival)

# Preliminary research
An HTTP server is a computer that provides output (HTTP response) in response to input (HTTP request) from a client using **sockets** in accordance with **HTTP**.  

Our journey began with the understanding that **HTTP is merely a format for input and output**.

| | steps | references |
|-----|-----|-----|
|1|Overview of the web world|<ul><li>["Webを支える技術 -HTTP、URI、HTML、そしてREST"](https://www.amazon.co.jp/Webを支える技術-HTTP、URI、HTML、そしてREST-WEB-PRESS-plus/dp/4774142042)</li><li>[tetz-akaneya/what-happens-when-JA](https://github.com/tetz-akaneya/what-happens-when-JA)</li></ul>|
|2|Become familiar with input/output using sockets|<ul><li>🔍 "tcp echo server in C"</li></ul>|
|3|Deepen understanding of HTTP|<ul><li>["Real World HTTP 第3版 ミニ版: 歴史とコードに学ぶインターネットとウェブ技術"](https://www.oreilly.co.jp/books/9784814400836/)</li><li>[RFC 9110 - HTTP Semantics (RFC 9110) 日本語訳](https://tex2e.github.io/rfc-translater/html/rfc9110.html)</li></ul>|

# Requirements Specification
In this section, we decide that _"what kind of HTTP/1.1 server should we make?"_  

This was decided with reference to the functionality provided by [nginx](https://nginx.org/). This is because _nginx_ is an HTTP/1.1 compliant web server.  

_nginx_ determines its response to the client based on items in the configuration file. The configuration file is passed as an argument at runtime.  

Therefore, the question  
_"what kind of HTTP/1.1 server should we make?"_  
is reduced to  
_"which of the [items that can be configured in _nginx_](https://nginx.org/en/docs/dirindex.html) should we support?"_  

After discussions with the team members, we came to the following conclusion:

| | overview |
|-----|-----|
|[Requirements Specification](https://github.com/tobeshota/webserv/wiki/Requirements-Specification)|Functional and non-functional Requirements we would like to achieve|
|[Corresponding setting item](https://github.com/tobeshota/webserv/wiki/Corresponding-setting-item)|Supported _nginx_ config items to achieve [Requirements Specification](https://github.com/tobeshota/webserv/wiki/Requirements-Specification)|

*As an aside, I really wanted to add **TLS handshake** and **proxy** functionality to webserv. If this could be implemented, webserv could be used as a server for many web applications. However, due to time constraints, these features were not included in this version of the project...*

# Design
According to [Emiller’s Guide To Nginx Module Development](https://www.evanmiller.org/nginx-modules-guide.html), _nginx_ follows the [Chain of Responsibility](https://refactoring.guru/design-patterns/chain-of-responsibility) principle.  

> If the handler does not produce an error, the filters are called. Multiple filters can hook into each location, so that (for example) a response can be compressed and then chunked. The order of their execution is determined at compile-time. Filters have the classic "CHAIN OF RESPONSIBILITY" design pattern: one filter is called, does its work, and then calls the next filter, until the final filter is called, and Nginx finishes up the response.

Following this principle, we designed *webserv* as follows: [Architecture diagram](https://github.com/tobeshota/webserv/wiki/Architecture-diagram).

# Implementation and testing
Each module listed in [Architecture diagram](https://github.com/tobeshota/webserv/wiki/Architecture-diagram) will be assigned to a team member for implementation.  
The following points were emphasized:

### Soft Aspects
* Trust the team members, show interest and respect, and support them.  
_I had my team members review my ideas many times. Their support was reassuring, and I learned a lot.  
On the other hand, I wonder if I really tried to understand my team members..._
* Consult about my situation.  
* Remain humble and take responsibility for the impact I have on others.  

### Technical Aspects
* Share a mutual understanding of the work schedule and the scope of responsibilities between team members.
* Make the intention behind changes clear and easily revisitable later.  
_e.g., include issue numbers in branch names, commit in meaningful units, etc._
* During code reviews for merges, consider whether the changes implement the intentions described in the issue with the least impact possible.


# After the Festival
_Some time has passed since we released webserv._  

_Now that the lingering excitement has finally begun to settle into memory,_  
_I find myself thinking—those days really were fun. I was alive back then._  

_It’s a wonderful feeling, to love a project._  
_And you know… [our spacewalk](https://scrapbox.io/guide-to-the-galaxy/) isn’t over just yet :D_