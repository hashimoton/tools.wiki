# Benchmark

## Access generators

### Siege

https://github.com/JoeDog/siege

#### Setup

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

#### Run

Send 50x10 requests without random delay.

```
$ siege -b -c 50 -r 10 --header 'X-Custom-Header: value' http://example.com/path/to/page.html 
```