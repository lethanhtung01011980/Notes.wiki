## Goals
* Victim to use HTTP proxy to connect to TCP targets.
* Once the connection with the server has been established, the proxy server continues to proxy the TCP stream to and from the client.
* Payload is store in HTTP GET / POST request

Sample
* Coonect to local proxy: `nc -vvn local-proxy 8888`
* Ask the proxy to connect to other server: `CONNECT other-target:80 HTTP/1.0`