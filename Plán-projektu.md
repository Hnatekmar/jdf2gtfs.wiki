Projekt se bude skládat ze dvou části, knihovny, kterou bude možné použít i v jiných projektech a jednoduché cli aplikace, která jí bude využívat k samotnému převodu.

## Postup při konverzi

1. Aplikace si nejdříve stáhne nejnovější zip obsahující soubory ve formátu JDF z [ftp společnosti CHAPS](ftp://ftp.cisjr.cz/JDF/JDF.zip).
2. Poté jej rozbalí a potřebná data si nahraje do lokální databáze.
3. Provede konverzi s pomocí poznatků získaných ve [srovnání formátů](https://github.com/Hnatekmar/jdf2gtfs/wiki/Srovn%C3%A1n%C3%AD-form%C3%A1t%C5%AF). Pravděpodobně se bude jednat o zavolání pár sql dotazů a vygenerování nových tabulek, které odpovídají formátu gtfs.
4. Výsledné tabulky odpovídající formátu gtfs se vyexportují do csv.

## Možná rozšíření
Aplikace může být rozšířitelná s pomocí různých parametrů z příkazové řádky. Zde je návrh parametrů, které by měla/mohla obsahovat.

| Parametr        | Význam                                                  |
|-----------------|---------------------------------------------------------|
| --help \| \-h   | Vytiskne na stdout nápovědu a skončí s kódem 0          |
| --jdf = XXX.zip | Převede soubor ve kterém se nachází data ve formátu jdf |
| --jdf_url = url | Stáhne data z jiného ftp serveru                        |

## Návratové kódy
V případě neopravitelné chyby aplikace skončí s příslušným chybovým kódem (a výpisem na stderr).

| Chybový kód | Význam                            |
|-------------|-----------------------------------|
| 0           | OK                                |
| 1           | Nelze stáhnout data z ftp serveru |
| 2           | Nelze otevřít souboru             |
| 3           | Nelze zapsat na disk              |