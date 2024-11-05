# Testing

## Benchmark

### Load Test


#### Apache Bench

100*10000 access to an authentication required page

```
$ ab -c 100 -n 10000 -A user:pasword http://localhost/path/to/page.html
```

#### Siege

https://github.com/JoeDog/siege

Setup

```
$ wget http://download.joedog.org/siege/siege-latest.tar.gz
$ tar zxf siege-latest.tar.gz
$ cd siege-4.1.6
$ ./configure && make
$ sudo make install
$ vi ~/.siege/siege.conf

parser = false

$
```

Run

Send 50x10 requests without random delay.

```
$ siege -b -c 50 -r 10 --header 'X-Custom-Header: value' http://example.com/path/to/page.html 
```

URLs from a file.

```
$ siege -b -c 100 -r 200 --header="Authorization: Basic abc..." --file urls.txt
** SIEGE 4.1.6
** Preparing 100 concurrent users for battle.
The server is now under siege...

```

## Writing Tests

### Gherkin

#### Gherkin Reference

https://cucumber.io/docs/gherkin/reference/

#### Guide

https://zenn.dev/jyoppomu/articles/4bd0ddfc75545b

https://web.dev/learn/testing/welcome?hl=ja

