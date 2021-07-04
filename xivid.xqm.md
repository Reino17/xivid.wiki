# 'xivid.xqm'
## De basis
Xivid is de XQuery Module *'xivid.xqm'*. De twee scripts (*'xivid.bat'* en *'xivid.sh'*) zijn enkel een hulpmiddel. Het bevat alle extractors, maar ook een aantal hulp-functies. Deze functies kun je rechtstreeks met `xidel` aanroepen door ze met de optie `--module` te importeren.
```
--module=xivid.xqm
--module="C:\Program Files\xivid\xivid.xqm"
--module='/usr/xivid/xivid.xqm'
```
Het belangrijkste om te weten is hoeveel parameters de functie verwacht, van welk type en wat je als output kunt verwachten. Ik neem `xivid:rtl()` (de RTL extractor) als voorbeeld.
```
declare function xivid:rtl($url as string) as object()? {
  [...]
};
```
De functie verwacht één input parameter; een [string](https://nl.wikipedia.org/wiki/Tekenreeks). Een url in dit geval. De output zal een [JSON object](https://nl.wikipedia.org/wiki/JSON) zijn.

`xivid.(bat|sh) -j <programma-url>` equivalent:
```
C:\>xidel -s --module=xivid.xqm -e "xivid:rtl('https://www.rtlxl.nl/programma/rtl-nieuws/703733a3-0b3a-381b-9bc4-4255626c89eb')"
```
```
$ xidel -s --module=xivid.xqm -e 'xivid:rtl("https://www.rtlxl.nl/programma/rtl-nieuws/703733a3-0b3a-381b-9bc4-4255626c89eb")'
```
Om het onderscheid duidelijk te maken begin ik de Windows commando's met `C:\>` en de Linux commando's met `$`.  
Om de commando's hierna nog een beetje compact en daardoor leesbaar te houden creëer ik een "url"-variabele en de globale "XIDEL_OPTIONS"-variabele, zodat ik de programma-url en de `xidel` opties `-s --module=xivid.xqm` niet iedere keer hoef in te vullen. `xidel` herkent de "XIDEL_OPTIONS"-variabele automatisch.
```
C:\>SET url=<programma-url>
C:\>SET "XIDEL_OPTIONS=--silent --module=xivid.xqm"
```
```
$ url='<programma-url>'
$ export XIDEL_OPTIONS='--silent --module=xivid.xqm'
```
Houd er dus rekening mee dat je normaal gesproken met de commando's hierna `-s --module=xivid.xqm` en bijv. `https://www.rtlxl.nl/programma/rtl-nieuws/703733a3-0b3a-381b-9bc4-4255626c89eb` altijd volledig in moet vullen.

## JSON ontleding
`xivid.(bat|sh) <programma-url>` equivalent:
```
C:\>xidel -e "xivid:rtl('%url%')/(formats)()[last()]/url"
```
```
$ xidel -e 'xivid:rtl("'$url'")/(formats)()[last()]/url'
```
`xivid.(bat|sh) -f hls-0 <programma-url>` equivalent:
```
C:\>xidel -e "xivid:rtl('%url%')/(formats)()[id='hls-0']/url"
```
```
$ xidel -e 'xivid:rtl("'$url'")/(formats)()[id="hls-0"]/url'
```
`xivid.(bat|sh) -f hls-$+hls-1 <programma-url>` equivalent:
```
C:\>xidel -e "xivid:rtl('%url%')/((formats)()[starts-with(id,'hls-')][last()],(formats)()[id='hls-1'])/url"
C:\>xidel -e ^"^
  xivid:rtl('%url%')/(^
    (formats)()[starts-with(id,'hls-')][last()],^
    (formats)()[id='hls-1']^
  )/url^
"

C:\>xidel -e "xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='hls-1'])/url"
C:\>xidel -e ^"^
  xivid:rtl('%url%')/formats/(^
    .()[starts-with(id,'hls-')][last()],^
    .()[id='hls-1']^
  )/url^
"
```
```
$ xidel -e 'xivid:rtl("'$url'")/((formats)()[starts-with(id,"hls-")][last()],(formats)()[id="hls-1"])/url'
$ xidel -e '
  xivid:rtl("'$url'")/(
    (formats)()[starts-with(id,"hls-")][last()],
    (formats)()[id="hls-1"]
  )/url
'

$ xidel -e 'xivid:rtl("'$url'")/formats/(.()[starts-with(id,"hls-")][last()],.()[id="hls-1"])/url'
$ xidel -e '
  xivid:rtl("'$url'")/formats/(
    .()[starts-with(id,"hls-")][last()],
    .()[id="hls-1"]
  )/url
'
```
`xivid.(bat|sh) -i <programma-url>` equivalent:
```
C:\>xidel -e "xivid:info(xivid:rtl('%url%'))"
```
```
$ xidel -e 'xivid:info(xivid:rtl("'$url'"))'
```

Toon video-url van video met `1280x720` resolutie:
```
C:\>xidel -e "xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"
```
```
$ xidel -e 'xivid:rtl("'$url'")/(formats)()[starts-with(resolution,"1280x720")]/url'
```

Toon tijdsduur als tijd:
```
C:\>xidel -e "xivid:rtl('%url%')/duration(duration) + time('00:00:00')"
```
```
$ xidel -e 'xivid:rtl("'$url'")/duration(duration) + time("00:00:00")'
```

## Video bekijken
Je kunt natuurlijk `xidel`'s output kopiëren en plakken in het input-venster van je favoriete mediaspeler, maar je kunt dit ook op verschillende manieren automatiseren.

### Eén video-url
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[last()]/url"
') DO @"C:\Program Files\MPC-HC\mpc-hc.exe" %A
```
```
$ mpv $(xidel -e 'xivid:rtl("'$url"')/(formats)()[last()]/url')
```

**Met een variabele**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[last()]/url"
') DO @SET v_url=%A

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/(formats)()[last()]/url" --output-format^=cmd
') DO @%A

C:\>"Program Files\MPC-HC\mpc-hc.exe" %v_url%
```
```
$ v_url=$(xidel -e 'xivid:rtl("'$url"')/(formats)()[last()]/url')

$ mpv $v_url
```

### Een video- en audio-url
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "join(xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='hls-1'])/url,' /dub ')"
') DO @"C:\Program Files\MPC-HC\mpc-hc.exe" %A
```
```
$ mpv $(xidel -e 'xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="hls-1"])/url')
```

**Met variabelen**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='hls-1'])/url
') DO @(IF NOT DEFINED url[0] (SET v_url[0]=%A) ELSE (SET v_url[1]=%A))

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='hls-1'])/url" --output-format^=cmd
') DO @%A

C:\>"Program Files\MPC-HC\mpc-hc.exe" %v_url[0]% /dub %v_url[1]%
```
```
$ v_url=($(xidel -e 'xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="hls-1"])/url'))

$ eval "$(
  xidel -e 'v_url:=xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="hls-1"])/url' --output-format=bash
)"

$ mpv ${v_url[0]} ${v_url[1]}
$ mpv ${v_url[*]}
```

### Video met specifieke resolutie
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"
') DO @"C:\Program Files\MPC-HC\mpc-hc.exe" %A
```
```
$ mpv $(xidel -e 'xivid:rtl("'$url"')/(formats)()[starts-with(resolution,"1280x720")]/url')
```

**Met een variabele**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"
') DO @SET v_url=%A

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"' --output-format^=cmd
') DO @%A

C:\>"Program Files\MPC-HC\mpc-hc.exe" %v_url%
```
```
$ v_url=$(xidel -e 'xivid:rtl("'$url"')/(formats)()[starts-with(resolution,"1280x720")]/url')

$ mpv $v_url
```

## Video downloaden
### Eén video-url
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[last()]/url"
') DO @ffmpeg -i %A -c copy <bestandsnaam>.mp4
```
```
$ ffmpeg -i $(xidel -e 'xivid:rtl("'$url"')/(formats)()[last()]/url') -c copy <bestandsnaam>.mp4
```

**Met een variabele**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[last()]/url"
') DO @SET v_url=%A

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/(formats)()[last()]/url" --output-format^=cmd
') DO %A

C:\>ffmpeg -i %v_url% -c copy <bestandsnaam>.mp4
```
```
$ v_url=$(xidel -e 'xivid:rtl("'$url"')/(formats)()[last()]/url')

$ ffmpeg -i $v_url -c copy <bestandsnaam>.mp4
```

### Een video- en audio-url
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/formats/x'-i {.()[starts-with(id,'hls-')][last()]/url} -i {.()[id='hls-1']/url}'"
') DO @ffmpeg %A -c copy <bestandsnaam>.mp4
```
```
$ ffmpeg $(xidel -e 'xivid:rtl("'$url"')/formats/x"-i {.()[starts-with(id,"hls-")][last()]/url} -i {.()[id="hls-1"]/url}"') -c copy <bestandsnaam>.mp4
```

**Met variabelen**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='hls-1'])/url
') DO @(IF NOT DEFINED url[0] (SET v_url[0]=%A) ELSE (SET v_url[1]=%A))

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='hls-1'])/url" --output-format^=cmd
') DO @%A

C:\>ffmpeg -i %v_url[0]% -i %v_url[1]% -c copy <bestandsnaam>.mp4
```
```
$ v_url=($(xidel -e 'xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="hls-1"])/url'))

$ eval "$(
  xidel -e 'v_url:=xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="hls-1"])/url' --output-format=bash
)"

$ ffmpeg -i ${v_url[0]} -i ${v_url[1]} -c copy <bestandsnaam>.mp4
```

### Een video- en ondertiteling-url
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/formats/x'-i {.()[starts-with(id,'hls-')][last()]/url} -i {.()[id='sub-1']/url}'"
') DO @ffmpeg %A -c copy -c:s srt -metadata:s:s language=dut <bestandsnaam>.mkv
```
```
$ ffmpeg $(xidel -e 'xivid:rtl("'$url"')/formats/x"-i {.()[starts-with(id,"hls-")][last()]/url} -i {.()[id="sub-1"]/url}"') -c copy -c:s srt -metadata:s:s language=dut <bestandsnaam>.mp4
```

**Met variabelen**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='sub-1'])/url
') DO @(IF NOT DEFINED url[0] (SET v_url[0]=%A) ELSE (SET v_url[1]=%A))

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/formats/(.()[starts-with(id,'hls-')][last()],.()[id='sub-1'])/url" --output-format^=cmd
') DO @%A

C:\>ffmpeg -i %v_url[0]% -i %v_url[1]% -c copy -c:s srt -metadata:s:s language=dut <bestandsnaam>.mkv
```
```
$ v_url=($(xidel -e 'xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="sub-1"])/url'))

$ eval "$(
  xidel -e 'v_url:=xivid:rtl("'$url"')/formats/(.()[starts-with(id,"hls-")][last()],.()[id="sub-1"])/url' --output-format=bash
)"

$ ffmpeg -i ${v_url[0]} -i ${v_url[1]} -c copy -c:s srt -metadata:s:s language=dut <bestandsnaam>.mp4
```

### Video met specifieke resolutie
```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"
') DO @ffmpeg %A -c copy <bestandsnaam>.mp4
```
```
$ ffmpeg -i $(xidel -e 'xivid:rtl("'$url"')/(formats)()[starts-with(resolution,"1280x720")]/url') -c copy <bestandsnaam>.mp4
```

**Met een variabele**

```
C:\>FOR /F "delims=" %A IN ('
  xidel -e "xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"
') DO @SET v_url=%A

C:\>FOR /F "delims=" %A IN ('
  xidel -e "v_url:=xivid:rtl('%url%')/(formats)()[starts-with(resolution,'1280x720')]/url"' --output-format^=cmd
') DO @%A

C:\>ffmpeg -i %v_url% -c copy <bestandsnaam>.mp4
```
```
$ v_url=$(xidel -e 'xivid:rtl("'$url"')/(formats)()[starts-with(resolution,"1280x720")]/url')

$ ffmpeg -i $v_url -c copy <bestandsnaam>.mp4
```

## Andere voorbeelden / functies
### Exporteer alle video-urls
```
C:\>xidel --xquery "let $fmts:=xivid:rtl('%url%')/(formats)() for $key in $fmts/id return x'{$key}:=''{$fmts[id=$key]/url}'''"
hls-0:='https://cdn-rtlvod-h7.akamaized.net/[...]/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8'
[...]
hls-6:='https://cdn-rtlvod-h7.akamaized.net/[...]/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)'

C:\>xidel --xquery "let $fmts:=xivid:rtl('%url%')/(formats)() for $key in $fmts/id return eval(x'{$key}:=''{$fmts[id=$key]/url}''')[0]"
hls-0 := https://cdn-rtlvod-h7.akamaized.net/[...]/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8
[...]
hls-6 := https://cdn-rtlvod-h7.akamaized.net/[...]/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)

C:\>xidel --xquery "let $fmts:=xivid:rtl('%url%')/(formats)() for $key in $fmts/id return eval(x'{$key}:=''{$fmts[id=$key]/url}''')[0]" --output-format=cmd
SET hls-0=https://cdn-rtlvod-h7.akamaized.net/[...]/manifest^(format^=m3u8-aapl^,encryption^=cbc^,Filter^=Quality^).m3u8
[...]
SET hls-6=https://cdn-rtlvod-h7.akamaized.net/[...]/QualityLevels^(4008000^)/Manifest^(video^,format^=m3u8-aapl^,filter^=Quality^,encryption^=cbc^)

C:\>FOR /F "delims=" %A IN ('
  xidel --xquery "let $fmts:=xivid:rtl('%url%')/(formats)() for $key in $fmts/id return eval(x'{$key}:=''{$fmts[id=$key]/url}''')[0]" --output-format^=cmd
') DO @%A

C:\>FOR /F "delims=" %A IN ('
  xidel --xquery ^"
    let $fmts:^=xivid:rtl^('%url%'^)/^(formats^)^(^)
    for $key in $fmts/id
    return
    eval^(x'{$key}:^=''{$fmts[id^=$key]/url}'''^)[0]
  ^" --output-format^=cmd
') DO @%A

C:\>ECHO %hls-0% && ECHO %hls-6%
https://cdn-rtlvod-h7.akamaized.net/[...]/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8
https://cdn-rtlvod-h7.akamaized.net/[...]/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)
```
In Bash is een verbindingsstreepje (`-`) in de naam van een variabele niet toegestaan. Die moet dus vervangen worden.
```
$ xidel --xquery 'let $fmts:=xivid:rtl("'$url'")/(formats)() for $key in $fmts/id return x"{replace($key,"-","_")}:=""{$fmts[id=$key]/url}"""'
hls_0:="https://cdn-rtlvod-h7.akamaized.net/ccdd5ea2-6fa6-4b50-ad8a-b7097c47d0d4/703733a3-0b3a-381b-9bc4-4255626c89eb.ism/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8"
[...]
hls_6:="https://cdn-rtlvod-h7.akamaized.net/ccdd5ea2-6fa6-4b50-ad8a-b7097c47d0d4/703733a3-0b3a-381b-9bc4-4255626c89eb.ism/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)"

$ xidel --xquery 'let $fmts:=xivid:rtl("'$url'")/(formats)() for $key in $fmts/id return eval(x"{replace($key,"-","_")}:=""{$fmts[id=$key]/url}""")[0]'
hls_0 := https://cdn-rtlvod-h7.akamaized.net/ccdd5ea2-6fa6-4b50-ad8a-b7097c47d0d4/703733a3-0b3a-381b
-9bc4-4255626c89eb.ism/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8
[...]
hls_6 := https://cdn-rtlvod-h7.akamaized.net/ccdd5ea2-6fa6-4b50-ad8a-b7097c47d0d4/703733a3-0b3a-381b-9bc4-4255626c89eb.ism/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)

$ xidel --xquery 'let $fmts:=xivid:rtl("'$url'")/(formats)() for $key in $fmts/id return eval(x"{replace($key,"-","_")}:=""{$fmts[id=$key]/url}""")[0]' --output-format=bash
hls_0='https://cdn-rtlvod-h7.akamaized.net/ccdd5ea2-6fa6-4b50-ad8a-b7097c47d0d4/703733a3-0b3a-381b-9bc4-4255626c89eb.ism/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8'
[...]
hls_6='https://cdn-rtlvod-h7.akamaized.net/ccdd5ea2-6fa6-4b50-ad8a-b7097c47d0d4/703733a3-0b3a-381b-9bc4-4255626c89eb.ism/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)'

$ eval "$(
  xidel --xquery 'let $fmts:=xivid:rtl("'$url'")/(formats)() for $key in $fmts/id return eval(x"{replace($key,"-","_")}:=""{$fmts[id=$key]/url}""")[0]' --output-format=bash
)"

$ eval "$(
  xidel --xquery '
    let $fmts:=xivid:rtl("'$url'")/(formats)()
    for $key in $fmts/id
    return
    eval(x"{replace($key,"-","_")}:=""{$fmts[id=$key]/url}""")[0]
  ' --output-format=bash
)"

$ printf '%s\n' $hls_0 $hls_6
https://cdn-rtlvod-h7.akamaized.net/[...]/manifest(format=m3u8-aapl,encryption=cbc,Filter=Quality).m3u8
https://cdn-rtlvod-h7.akamaized.net/[...]/QualityLevels(4008000)/Manifest(video,format=m3u8-aapl,filter=Quality,encryption=cbc)
```

### `xivid:m3u8-to-json()`
```
C:\>xidel -e "xivid:m3u8-to-json('https://d3pvma9xb2775h.cloudfront.net/live/omropfryslan/stream04/index.m3u8')"
$ xidel -e 'xivid:m3u8-to-json("https://d3pvma9xb2775h.cloudfront.net/live/omropfryslan/stream04/index.m3u8")'
[
  {
    "id": "hls-0",
    "format": "m3u8[manifest]",
    "url": "https://d3pvma9xb2775h.cloudfront.net/live/omropfryslan/stream04/index.m3u8"
  },
  [...]
  {
    "id": "hls-4",
    "format": "m3u8[h264+aac]",
    "resolution": "1920x1080@25fps",
    "bitrate": "5760kbps",
    "url": "https://d3pvma9xb2775h.cloudfront.net/live/omropfryslan/stream04/1080p/prog_index.m3u8"
  }
]
```

### `xivid:adjust-dateTime-to-dst()`
```
C:\>xidel -e "xivid:adjust-dateTime-to-dst('2020-07-01T07:00:00Z')"
$ xidel -e 'xivid:adjust-dateTime-to-dst("2020-07-01T07:00:00Z")'
2020-07-01T09:00:00+02:00
```
Terwijl het in Engeland (UTC+0 tijdzone) op 1 juli 2020 7 uur 's ochtends was, was het in Nederland 2 uren later (UTC+1 tijdzone + zomertijd). Invoer als string of dateTime.

### `xivid:string-to-utc-dateTime()`
```
C:\>xidel -e "xivid:string-to-utc-dateTime('1 juli 2020 9:00')"
$ xidel -e 'xivid:string-to-utc-dateTime("1 juli 2020 9:00")'
2020-07-01T07:00:00Z
```
Terwijl het in Nederland (UTC+1 tijdzone + zomertijd) op 1 juli 2020 9 uur 's ochtends was, was het in Engeland 2 uren vroeger (UTC+0 tijdzone). Invoer als string.

### `xivid:bin-xor()`
```
C:\>xidel -e "xivid:bin-xor(33,73)"
$ xidel -e 'xivid:bin-xor(33,73)'
104
```
Om *'xivid_notes.txt'* maar even te citeren...
>     33_10  = 0100001_2
>     73_10  = 1001001_2
>              ------- XOR
>     104_10 = 1101000_2   # Output is alleen 1 als input 0 én 1 of 1 én 0 is.
