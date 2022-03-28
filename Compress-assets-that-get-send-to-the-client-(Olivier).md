## Waarom assets compressen?
Het compressen van je assets zorgt ervoor dat je bestanden minder groot worden. Het gevolg van kleinere bestanden is een webpagina die sneller inlaadt.

## Soorten bestanden
Wat voor soorten bestanden zijn er die je kunt compressen?

**Populaire audio formaten:**
* .mp3
* .m4a
* .aac
* .ogg
* .wav

**Populaire video formaten:**
* .mp4
* .mov
* .wmv
* .avi
* .mpeg-2

**Populaire afbeelding formaten:**
* .png
* .jpg
* .gif
* .svg
* .apng
* .avif

## Audio bestanden compressen
Het compressen van audio bestanden kan via veel websites.

Een aantal voorbeelden hiervan zijn:
* www.onlineconverter.com
* www.compress.com
* www.media.io

Van deze websites is compress.com het beste. Ze doen in principe allemaal hetzelfde, alleen op compress.com kun je de quality van het bestand een cijferwaarde geven. Op media.io en onlineconverter.com heb je 5 preset qualities.

## Video bestanden compressen
Video's kun je net als audio bestanden compressen via websites.

Een paar voorbeelden:
* www.freeconvert.com
* www.veed.io

Deze websites werken in principe prima, maar je hebt er niet heel veel opties bij.
Zelf gebruik ik liever software voor het compressen van video's. Dit is omdat het een stuk makkelijker is om bijvoorbeeld je video bestandgrootte en lengte in verhouding te zetten (video van 10s = 5mb).

De software die ik gebruik is HandBrake. Je hebt talloze opties om je video perfect te compressen. Ook heb je geen limieten die wel vaak op websites staan zoals een maximaal aantal bestanden of een maximale bestandgrootte.

![Screenshot 2022-03-28 at 11 07 32](https://user-images.githubusercontent.com/84870001/160365098-9b32ba5b-1157-4aa6-9e29-7ec482c24321.png)
 
## Afbeeldingen compressen
Afbeeldingen compressen is net als audio bestanden prima te doen via websites in je browser. Zelf gaat mijn voorkeur uit naar software omdat je afbeeldingen verreweg het meeste tegenkomt en het een stuk sneller gaat met software.

Voorbeelden van websites:
* www.tinypng.com
* www.iloveimg.com

De software die ik gebruik is
ImageOptim. Ik kan met 2 clicks een bestand openen in ImageOptim. Die compresst hem en vervangt het originele bestand automatisch.

![Screenshot 2022-03-28 at 11 14 28](https://user-images.githubusercontent.com/84870001/160366399-db903a80-cc9b-40c7-b7ca-7d95a8384272.png)

## Middleware
Er bestaan handige middleware die je helpen bij het compressen van de response bodies. Een npm die dit toepast is compression.

https://www.npmjs.com/package/compression

Deze module heeft support voor deflate en gzip.

Compression maakt gebruik van zlib documentatie: https://nodejs.org/api/zlib.html

Verder zijn er belangrijke functies die niet in de zlib documentatie staan:

**chunkSize:** Default - `zlib.Z_DEFAULT_CHUNK of zlib.Z_16384`

**filter:** De filter functie heet `filter(req, res)`, wanneer het response compressed kan worden is de return van de functie `true`, wanneer dit niet kan is de return `false`.

De filter functie gebruik de compressible module https://www.npmjs.com/package/compressible om te bepalen of het content type compressbaar is met de functie `res.getHeader('Content-Type')`.

**level:** Met het level wordt bepaald hoeveel er compressed wordt. Het level gaat van -1 tot 9:

`* -1 Default compression level (also zlib.Z_DEFAULT_COMPRESSION).`

`* 0 No compression (also zlib.Z_NO_COMPRESSION).`

`* 1 Fastest compression (also zlib.Z_BEST_SPEED).`

`* 2`

`* 3`

`* 4`

`* 5`

`* 6 (currently what zlib.Z_DEFAULT_COMPRESSION points to).`

`* 7`

`* 8`

`* 9 Best compression (also zlib.Z_BEST_COMPRESSION).`

**memLevel:** Hiermee wordt bepaald hoeveel geheugen er gebruikt wordt voor de internal compression met een waarde van 1 tot 9, default = 8.

`zlib.Z_DEFAULT_MEMLEVEL`