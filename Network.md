# Network

## HTTP Request

### h2c - headers to curl

https://curl.se/h2c/

### Cache related headers

#### HTTP Caching Tests

https://cache-tests.fyi/

#### Tests for HTTP Caches
https://github.com/http-tests/cache-tests/tree/main

#### IIJ engineers Blog HTTPキャッシュを使いこなして、Webアプリを快適に

https://eng-blog.iij.ad.jp/archives/18584

#### Fastly

https://www.fastly.com/documentation/guides/full-site-delivery/caching/about-cache-control-headers/

## IP Address

### AWS

curl https://checkip.amazonaws.com/


## Dummy Response

### httpstat.us

https://httpstat.us/
https://github.com/aaronpowell/httpstatus

```
$ curl -I http://httpstat.us/400
```

## Proxy

### Charles

https://www.charlesproxy.com/

### Fiddler

https://www.telerik.com/fiddler

### goproxy

https://github.com/elazarl/goproxy

Responds with 400 for a specific URL.

demoproxy.go
```
package main
 
import (
        "flag"
        "github.com/elazarl/goproxy"
        "log"
        "net/http"
        "regexp"
)
 
func sorry(r *http.Request, ctx *goproxy.ProxyCtx) (*http.Request, *http.Response) {
        log.Print("Sorry! 400 Bad Request!!")
        response := goproxy.NewResponse(r, "text/html", 400,
`<html>
<body>
<h1>Sorry! 400 Bad Request!!</h1>
</body>
</html>`)
        return r, response
}
 
func main() {
        verbose := flag.Bool("v", false, "Responds with 400 for a specific URL.")
        addr := flag.String("addr", ":8080", "proxy listen address")
        flag.Parse()
        proxy := goproxy.NewProxyHttpServer()
        proxy.Verbose = *verbose
 
        url := regexp.MustCompile(`/path/of/bad/request`)
        proxy.OnRequest(goproxy.UrlMatches(url)).DoFunc(sorry)
 
        log.Fatal(http.ListenAndServe(*addr, proxy))
}
```

### HTTP History

#### Roy Fielding interview

https://experienceleague.adobe.com/en/docs/events/adobe-developers-live-recordings/2021/feb2021/http-how-started-going


## DNS

### DNS Propagation Checker

https://www.whatsmydns.net/

### Whois

#### JPRS

https://whois.jprs.jp/

#### CMAN
 
https://www.cman.jp/network/support/ip.html

##### Sakura Internet

https://domain.sakura.ad.jp/whois/

#### ICANN

https://lookup.icann.org/en

#### Who.is

https://who.is/

#### Linux command

```
# dnf install whois
# whois example.com
```

## Protocol

#### RFC1958 Architectural Principles of the Internet

https://www.ietf.org/rfc/rfc1958.txt
>   3.9 Be strict when sending and tolerant when receiving.
>   Implementations must follow specifications precisely when sending to
>   the network, and tolerate faulty input from the network. When in
>   doubt, discard faulty input silently, without returning an error
>   message unless this is required by the specification.

### Well-known ports

#### IANA Service Name and Transport Protocol Port Number Registry

https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml


### Statistics

#### Hurricane Electronic Internet Statistics

https://bgp.he.net/report/netstats#_netstats


## Guides
https://www.janog.gr.jp/meeting/janog54/wp-content/uploads/2024/06/janog54-showint-tsuchiya.pdf

## Linux network stack
https://zenodo.org/records/14179366

## CDN

### Fastly

#### Network services resource limits
https://docs.fastly.com/products/network-services-resource-limits