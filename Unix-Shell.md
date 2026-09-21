# Unix Shell

## Bash

### Variables

```
$ echo $PARAM1
$
$ PARAM1=value1
$ 
$ echo $PARAM1
value1
$
$ set | grep PARAM1
PARAM1=value1
$
$ export PARAM1
$
$ env | grep PARAM1
PARAM1=value1
$
$ export -n PARAM1
$
$ env | grep PARAM1
$
$ echo $PARAM1
value1
$
$ unset PARAM1
$
$ echo $PARAM1

$
```

## Files


#### Update permission of all directories under a tree

```
$ find /path/to/parentdir -type d -exec chmod 755 {} +
```

#### ls -l without user/group

```
ls ()
{
    if [[ "$1" == "-l" ]]; then
        command ls -go --time-style=long-iso "$@";
    else
        command ls -F "$@";
    fi
}
```

## Process

### GNU Parallel

https://www.gnu.org/software/parallel/

### Send 100 requests in parallel

```
$ echo 'curl http://localhost/path/to/page' > curl.txt
$ for i in {1..100}; do cat curl.txt ; done | parallel -P 100
```

## MSYS2

```
$ cygpath -aw .
$ cygpath -aw .
C:\tools\network\browser-shortcuts
```

## GUI

### Zenity / Yad

#### Zenity マニュアル

https://help.gnome.org/users/zenity/stable/index.html.ja

```
$ sudo apt install zenity
$ zenity --file-selection
```

#### [zenity --notification でデスクトップ通知する](https://ytyaru.hatenablog.com/entry/2020/04/23/000000)

https://ytyaru.hatenablog.com/entry/2020/04/23/000000https://github.com/v1cont/yad

#### Yad - GitHub

https://github.com/v1cont/yad

#### Yadメモ

https://www.kabipan.com/densan/yad.html