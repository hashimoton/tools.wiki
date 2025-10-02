# Text Processing


## Unix Commands

### Split file

#### csplit

https://ja.manpages.org/csplit

Split longlong.log to log00 to logNN by regex pattern
```
$  csplit -z -f log longlong.log '/regex pattern/' '{*}'
```

### Generate text of a pattern

### Long text

```
$ printf 'a%.0s' {1..100}
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa$

$ url='http://localhost/'$(printf 'a%.0s' {1..100})
$
$ echo $url
http://localhost/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
$
```


#### 

### Structured data

#### Split a string into an array, treating quoted sections as single elements

```
$ echo '1 "2 3" 4 "5 67 8" "9"' | ruby -r shellwords -ne 'f=Shellwords.split($_); p f'
["1", "2 3", "4", "5 67 8", "9"]
$
```

#### Extract specified fields, treating quoted sections as single elements

```
$ echo '1 "2 3" 4 "5 67 8" "9"' | awk -v FPAT='([^ ]+)|(\"[^\"]+\")' '{print $3, $5}'
4 "9"
```

## Natural Language

### Noun extraction

https://github.com/dereckson/extract-proper-nouns/blob/master/extract-proper-nouns

#### POS Tagger

https://winkjs.org/wink-pos-tagger/

#### Parts of Speech

https://www.npmjs.com/package/parts-of-speech

## Data Formats

### JSON

#### jq

https://jqlang.github.io/jq/manual/

### XML

#### xmllint

```
$ pacman -S msys/xmllint
```

```
$ xmllint --format sample.xml
```

```
$ cat sample.xml | xmllint --format -
```

### CSV

#### Millar 

https://miller.readthedocs.io/en/latest/10min/

#### XML、JSON、YAML変換などに便利なツールまとめ

https://qiita.com/YutoYasunaga/items/c9d71438264aecfdfa9a

### Base64

```
$ base64 -d b64encoded.txt
```

```
$ cat b64encoded.txt | base64 -d -
```

## Editors

### VS Code

#### ast-grep VS Code

https://zenn.dev/hd_nvim/articles/e49ef2c812ae8d

### IntelliJ
https://pleiades.io/help/idea/structural-search-and-replace.html
