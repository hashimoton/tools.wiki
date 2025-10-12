# Date and Time

## Conversion

### Unix time to readable time

#### Basic

```
$ date +"%F %T"
2025-10-12 17:20:29
$
alias now='date +"%F %T"'
$ 
$ now
2025-10-12 17:21:12
$
```

```
$ date +"%s"
1759927773
$
$ date -d @1759927773
Wed Oct  8 21:49:33 JST 2025
$
```

#### Current time in UTC

```
$ TZ=UTC date +"%F %T"
2025-10-12 08:22:07
```

#### Current time in JST (UTC+0900)

```
$ TZ=UTC-9 date +"%F %T"
2025-10-12 17:22:43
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