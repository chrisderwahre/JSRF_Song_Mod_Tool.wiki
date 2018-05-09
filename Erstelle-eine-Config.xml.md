Wie erstellt man eine gute Config datei?!

Zum erstellen der XML datei, es muss mit der Zeile anfangen:

`<?xml version="1.0" encoding="UTF-8"?>`

um zu funktionieren, die Zweite Zeile muss so aussehen:

`<Config>`

und die letzte so:

`</Config>`

in den Zeilen können diese Option verwendet werden:

`<XBoxIP>XBox IP hier</XBoxIP>` zum setzen der XBox IP

`<XBoxPort>XBox Port hier</XBoxPort>` zum setzen des XBox Port's (der standard ist `21`)

`<XBoxUser>XBox Nutzer hier</XBoxUser>` zum setzen des XBox Nutzer's (der standard ist `xbox`) 

`<XBoxPassword>XBox Passwort hier</XBoxPassword>` zum setzen des XBox Passwort's (der standard ist `xbox`) 

`<XBoxSongPath>XBox Song Pfad hier</XBoxSongPath>` zum setzen des XBox Song Pfad's (Das kann sich von nutzer zu nutzer ändern, aber der Standard und das Format ist: `/E/Games/Jet Set Radio Future/Media/Z_ADX/BGM`)

`<LocalSongPath>Lokaler Song Pfad hier</LocalSongPath>` zum setzen des Lokalen Song Pfad's ein beispiel: `C:\Users\Chris\Desktop\Jet Set Radio Future\Media\Z_ADX\BGM`

Hier ist meine Config.xml:

```
<?xml version="1.0" encoding="UTF-8"?>
<Config>
	<XBoxIP>192.168.0.2</XBoxIP>
	<XBoxPort>21</XBoxPort>
	<XBoxUser>xbox</XBoxUser>
	<XBoxPassword>xbox</XBoxPassword>
	<XBoxSongPath>/E/Games/Jet Set Radio Future/Media/Z_ADX/BGM</XBoxSongPath>
	<LocalSongPath>J:\Emulatoren\Jet Set Radio Future\Media\Z_ADX\BGM</LocalSongPath>
</Config>	
```