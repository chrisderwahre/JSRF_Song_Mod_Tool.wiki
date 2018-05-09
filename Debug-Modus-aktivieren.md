Wie aktiviere ich den Debug Modus / die Debug Konsole (BETA)?

Erstelle eine `Config.xml` mit [dem](https://github.com/chrisderwahre/JSRF_Song_Mod_Tool/wiki/Erstelle-eine-Config.xml) tutorial und du kannst los legen.

Als erstes öffne `Config.xml` ein einem Editor deiner wahl, 

mache eine neue Zeile mit: 

`<DebugMode>TRUE</DebugMode>`

hier ist eine Komplette `Config.xml` mit dem Debug Modus (das ist meine `Config.xml`):

```
<?xml version="1.0" encoding="UTF-8"?>
<Config>
	<XBoxIP>192.168.0.2</XBoxIP>
	<XBoxPort>21</XBoxPort>
	<XBoxUser>xbox</XBoxUser>
	<XBoxPassword>xbox</XBoxPassword>
	<XBoxSongPath>/E/Games/Jet Set Radio Future/Media/Z_ADX/BGM</XBoxSongPath>
	<LocalSongPath>J:\Emulatoren\Jet Set Radio Future\Media\Z_ADX\BGM</LocalSongPath>
	<DebugMode>TRUE</DebugMode>
</Config>	
```