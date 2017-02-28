# Leltárkészítés
## Technikai leírás
A leltárkészítés form táblázatát feltöltő eljárás leírása.  
GET_LELTAR_BESZARAS
* (Paraméterek: raktár id, időponti-e, dátum, beszerzési ár típusa, cikk id, gyártási számonkénti bontás, gyártási szám)  
* Működése:  
    1. Először azt ellenőrzi le, hogy van e készlet az aktuális cikktípusból. Ez jelenleg alapanyag, szolgáltatás vagy késztermék. Értelem szerűen a szolgáltatásból nincs készlet és a procedúra leáll.  
    1. Berántja a cikkek adatait a CIKK táblából majd egyesével ellenőrzi az összesből rendelkezésre álló készletet a beállított vezérlők alapján.  
        1. Összesített készlet (nincs raktár kiválasztva) és gyártási számonkénti bontás szerint
		Először lekérdezi a KESZLET táblából az adott cikkhez, hogy mekkora készlet áll rendelkezésre. Ezután a NAPLO táblából előjelesen (negatív ha kimenő, pozitív ha bejövő) ugyanezt, majd lefuttatja a procedúrát (GET_BESZAR_TIPUSOS) ami kiszámolja a beszerzési árát a cikknek a beszerzési ár típusa alapján. Az eljárás egyik paramétere az aktuális készlet, ami ebben az esetben az első lekérdezés eredményének és a második lekérdezésnek a különbsége. (készlet - napló készlet)  
        1. Egyébként  
            1. Időponti leltár:  
		Lekérdezi az összes raktárból vagy a kiválasztott raktárból az adott cikkhez a készletet előjelesen (negatív ha kimenő, pozitív ha bejövő) a NAPLO táblából majd lefuttatja a procedúrát (GET_BESZAR_TIPUSOS) ami kiszámolja a beszerzési árát a cikknek a beszerzési ár típusa alapján. Visszatérési érték a beszerzési ár lesz az adott típushoz (átlag, fifo, utolsó), majd ebből és a készletből kiszámolja a beszerzési értéket.  
            1. Nem időponti leltár:
		Lekérdezi az összes raktárból vagy a kiválasztott raktárból az adott cikkhez a készletet a KESZLET táblából majd lefuttatja a procedúrát (GET_BESZAR_TIPUSOS) ami kiszámolja a beszerzési árát a cikknek a beszerzési ár típusa alapján. Visszatérési érték a beszerzési ár lesz az adott típushoz (átlag, fifo, utolsó), majd ebből és a készletből kiszámolja a beszerzési értéket.

A beszerzési árak kalkulációjánál használt eljárás leírása.  
GET_BESZAR_TIPUSOS  
* (Paraméterek: cikk id, a beszerzési ár típusa, a cikkhez tartozó készlet mennyisége, raktár id, időponti-e, dátum)  
* Működése:
    1. Csak azokkal a bizonylatokkal számol ami beszerzési árkategóriába tartozik (nem eladási, csak ez a kettő van).  
    1. Megnézi a beszerzési ár típusát (utolsó, fifo, átlagolt)  
        1. Utolsó beszerzési ár  
            Kiválasztja az első árat a BIZONYLATTETEL táblából az adott cikkhez arról a bizonylatról amin ez a cikk szerepel, utoljára hozták létre és a bizonylat beszerzési bizonylat (árkategória).
        1. Átlagolt beszerzési ár  
            * Csak akkor számolható beszerzési ár, ha van készlet az adott cikkből  
            1. Ha összesített raktárból kell az átlagolt beszerzési árat számolni:  
                1. A nem álraktárakból (valószínűleg a 0-ás JELZO-vel rendelkező raktárakról van szó) összesíti a beszerzési értéket az adott cikkhez. KESZLET táblából szummáz.
                1. Ha időponti leltár volt, akkor a naplóból visszagörgeti addig az időpontig a beszerzési értéket. A mennyiség már vissza volt görgetve. NAPLO táblából szummáz.
                1. Az előzőleg kiszámolt összes beszerzési értéket csökkenti a visszagörgetett értékkel, majd kiszámolja a beszerzési árat.
            1. Ha nem összesített raktárból kell az átlagolt beszerzési árat számolni, akkor a KESZLET táblából kiválasztja az első árat az adott cikkhez.
        1. FIFO  
            * Csak akkor számolható beszerzési ár, ha van készlet az adott cikkből  
            1. Végiglépked azokon a bizonylattételeken amik olyan bizonylaton vannak amiknek a STATUS-a 0 (?) és bejövő bizonylatok, csak azokat a tételeket nézi amik megegyeznek azzal a cikkel amit paraméterben kapott, vagy nem időponti leltár, vagy időponti leltár és a bizonylat dátuma az időpont előtt van, (TODO: raktáras feltételt a faszom se érti). Ennek eredménye egy mennyiség és egy aktuális beszerzési ár az adott cikkhez a bizonylattételek alapján (nem KESZLET, nem NAPLO). Ebből számolható az összes beszerzési érték:  
                * Ha az eljárás paraméterében megkapott készlet (az adott cikkhez) kisebb, mint az előbb kapott bizonylattételekből számolt mennyiség, akkor az összes beszerzési érték az előbbi beszerzési ár és a készlet szorzata, egyébként a beszerzési ár és a bizonylattételekből kapott mennyiség szorzata. Ez az érték minden iterációval bővül. A készlet értéke pedig csökken a kapott mennyiséggel. 0-nál tovább nem csökkenthető a készlet.  
            1. Ha az átnézett bizonylattételek mennyisége meghaladta vagy átlépte a paraméterben kapott készletet akkor a beszerzési ár 0 lesz egyébként az összes beszerzési érték és a maradék készlet hányadosa.

### Példa a kalkulációra:  
    Saját készítésű termék (cikk), legyen kóla.
	1. 1 adott raktárhoz bevételeztem 100db-ot 100 Ft-ért.
	2. Évzárás után 100db van a nyitókészleten 100 Ft-ért.
		Mindhárom árképzéssel 100 Ft a cikk értéke.
	3. Bevételeztem 50db-ot 150 Ft-ért.
		Az utolsó ár 150 Ft.
		FIFO és átlagár 116,66 Ft.
	4. Bevételeztem 50db-ot 200 Ft-ért.
		Az utolsó ár 200 Ft.
		FIFO és átlagár 137,50 Ft.
	5. Eladtam 75db-ot.
		Az utolsó ár 200 Ft.
		FIFO ár 160 Ft: (50x200 + 50x 150 + 25x 100) / (50 + 50 + 25) = 160.
		Átlagár 137,50 Ft.
	6. A csaló form-mal módosítottam a készletet (év közben) ebből a termékből.
		Nem történt semmi, nem módosult sem a készlet, sem az ára.
	7. Lezártam az évet, majd újra módosítottam a készletet 125 db-ról 150 db-ra, az árat változatlanul 200 Ft-on hagytam.
		Mindhárom árképzéssel 200 Ft lett a cikk értéke.

## Üzleti leírás  
    * A vezérlők beállításai alapján:  
    1. Összesített készlet (nincs raktár kiválasztva) és gyártási számonkénti bontás szerint
        * A kalkuláció a készlet és a napló alapján történik. Az összes raktárban található készlethez hozzáadódik vagy kivónódik a bejövö vagy kimenő forgalom mennyisége. Kimenő kivonódik, bejövő hozzáadódik a készlethez.  
        * Időponti leltár esetében csak a kiválasztott dátumig számolódik ki a készlet
    1. Ha nem összesített készlet van kiválasztva vagy nem gyártási számonkénti bontás
        * Ez lehet időponti vagy nem időponti leltár
        1. Időponti: Ez a kiválasztott raktárból számolja a készletet csak a napló alapján, majd ez alapján kalkulálja a kiválasztott beszerzési árat.  
        1. Nem időponti: A kiválaszott raktárból számolja a készletet, majd ez alapján kalkulálja a kiválasztott beszerzési árat.  

# Készletlekérdezés
## Technikai leírás
A készletlekérdezés form táblázatát feltöltő eljárás leírása.  
GET_LELTAR_ALAP  
* (Paraméterei: raktár id, árkategória, gyártási számonkénti bontás, iparbiztonsági kategória)  
* Működése:  
    1. Ha nincs gyártási számonkénti bontás
        1. Ha nincs megadva iparbiztonsági kategória akkor CIKK táblából kiválaszt minden cikket, lekérdezve a fontosabb adatokat (id, név, csoport, cikkszám stb.), a KESZLET táblából a rendelkezésre álló mennyiséget az összes raktárból ami nem álraktár (JELZO = 0) és a CIKKARAK táblából az egységárat egyébként csak azokat a cikkeket adja vissza amik a megadott iparbiztonsági kategóriába tartoznak.
    1. Ha van gyártási számonkénti bontás 
        1. Ugyanaz mint az első csak itt a null értékek nincsenek megengedve 

## Üzleti leírás
    * A cikkek mennyisége a nyitókészlet alapján kalkulálódik, a beszerzési áraik pedig a cikknyilvántartásban megadott árak alapján.