# Srovnání formátů
Nejdříve je nutné určit, jaká data je potřeba z JDF extrahovat a zda vůbec nabízí všechny položky, které požaduje GTFS. Za tímto účelem byla vytvořena tato stránka na které se nachází přehled požadovaných dat GTFS a jejích dostupnost či nedostupnost v JDF.

Formát GTFS se skládá z textových souborů ve formátu csv. Níže jsou uvedeny jejích názvy s položkami, které vyžadují. Pokud je položka povinná a neexistuje k ní ekvivalent v JDF je uvedená s možností její náhrady. Pokud je nepovinná a není pro ní možnost náhrady, tak je vynechána v opačném případě je také uvedena.

## Agency
V souboru agency se nachází popis jednotlivých dopravců.

### agency_id ✓
Unikátní id dopravce lze jej získat v souboru dopravci položka [*IČ*](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5).

### agency_name ✓
Jméno dopravce lze jej získat v souboru dopravci položka [*Obchodní jméno*](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5).

### agency_timezone ✓
Časová zona dopravce v tomto případě to bude konstanta **Europe/Prague**. Předpokládá se, že se JDF používá pouze na území ČR v případě, že by se toto změnilo bude třeba udělat úpravu.

### agency_lang ✓
ISO 639-1 reprezentující jazyk dopravce. Opět lze nahradit konstantou **cs**.

### agency_phone ✓
JDF nabízí čísel hned [několik](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5) a z dokumentace GTFS není přímo jasné, které je možné použít. Proto bude použita položka *Telefon sídla*, která je povinná.

### agency_fare_url ✓
Lze vytvořit za předpokladu, že bude specifikovaná nepovinná položka [*www*](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5).

### agency_email ✓
Situace je podobná jako s agency_fare_url. Pokud se v datech bude nacházet položka [*E-mail*](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5) lze jí vytvořit jinak to není možné.

## Stops
Obsahuje informace o zastávkách.

### stop_id ✓
Unikátní identifikátor zastávky

### stop_name ✓
Vzniká spojením *Název obce* + *část obce* + *bližší místo* dle [dokumentace](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=3)

### Poziční parametry stop_lon a stop_lat ✓
Je nutné vytáhnout z alternativních zdrojů dat jako je například projekt [open street map](http://wiki.openstreetmap.org/wiki/Cs:Tag:highway%3Dbus_stop)

## Routes
Obsahuje informace o jednotlivých linkách

### route_id ✓
Lze dosadit číslo spoje z tabulky [Linky](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5)

### route_short_name a route_long_name ✓
Jelikož [Linky](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=5) obsahují pouze jeden název je třeba specifikovat pouze *route_short_name* (dle [dokumentace](https://developers.google.com/transit/gtfs/reference/routes-file)) do kterého dosadíme hodnotu *Název linky*

### route_type ✓
V tomto případě to bude konstanta **3** (autobus)

## Trips ✓
Reprezentuje cestu linky spojením routes, calendar 

### route_id ✓
Zde se dosadí id z tabulky [zasspoje](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=7)

### service_id ✓
Spojuje cestu s kalendářem. Kalendář obsahuje informace o tom, zda spoj jezdí v určitý den a pokud ano v jakém časovém rozsahu. Tyto údaje (a mnohem víc) je potřeba vyčíst z tabulky caskody a zapsat jí před vytvořením tohoto záznamu.

### trip_id ✓
Unikátní id přiřazené tomuto záznamu (je nutné jej generovat, jelikož nevychází z existující tabulky).

## Stop_times
Uchovává si údaje o dojezdech jednotlivých dopravních prostředků. Bude jí potřeba vygenerovat s pomocí tabulky [zasspoje](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=7).

### arrival_time a departure_time ✓
V případě nepřítomnosti času příjezdu lze použít stejný časový údaj, jako čas odjezdu.

### stop_id ✓
Id zastávky (políčko [Číslo zastávky](https://www.chaps.cz/files/cis/jdf-1.10.pdf#page=7))

### stop_sequence ✓
Pořadí ve které se zastávka nachází. Teoreticky jí lze dopočítat z času dojezdu JDF jí totiž neuvádí.

### trip_id ✓
Číslo cesty, které bylo vygenerováno.

