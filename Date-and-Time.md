# Date and Time

## Conversion

### Unix time to readable time

#### Basic

```
$ date +"%s"
1759927773
$
$ date -d @1759927773
Wed Oct  8 21:49:33 JST 2025
$
```

#### msec and UTC

```
$ TZ=UTC date -d @$((1759927773123/1000))
Wed Oct  8 12:49:33 UTC 2025
$
```



## Measurement

### Elapsed Time

```
C:\>time /T & echo hello & time /T
21:00
hello
21:00

C:\>
```

## Schedule

### Schedule

#### 調整さん
https://chouseisan.com/