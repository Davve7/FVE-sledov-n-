# Sledování elektřiny
Nahraj všechny soubory (index.html, manifest.webmanifest, sw.js, apple-touch-icon.png, icon-192.png, icon-512.png, README.md; soubor shelly-pro3em.js nahrávat nemusíš, je to kopie skriptu pro Shelly) do kořene repozitáře na GitHubu. Starý `icon-512.PNG` a soubory `.txt` smaž.
Na iPhonu otevři stránku v Safari -> Sdílet -> Přidat na plochu.
Po aktualizaci aplikaci na iPhonu zavři (přejetím nahoru) a otevři znovu; případně ji jednou otevři v Safari, ať se nahraje nová verze (cache fve-v39).
Roční shrnutí: tlačítko „Otevřít report · PDF“ otevře náhled. „Uložit / sdílet PDF“ na iPhonu otevře sdílení (Uložit do Souborů), na počítači stáhne PDF; „Sdílet text“ / „Zkopírovat text“ pošle shrnutí jako text; „Tisk“ je jen mimo iPhone.

Automatický odečet ze Shelly Pro 3EM (jednou denně v 0:00):
1. V Záloha → Cloud synchronizace vlož do Firebase nová pravidla (blok „Bezpečná pravidla“ obsahuje i část „shelly“) a přihlas se.
2. V Záloha → „Automatický odečet ze Shelly Pro 3EM“ klepni na „Zkopírovat skript“ (adresa databáze a tvoje UID se doplní samy).
3. V rozhraní Shelly: Scripts → Add script → vlož, ulož, zapni „Run on startup“ a spusť. Hned se pošle zkušební odečet; dál každý den v 0:00.
4. V aplikaci „Načíst odečty ze Shelly“ → na kartě Elektřina se objeví denní odběr a přetok.
Časové pásmo v Shelly musí být Europe/Prague, jinak se odečet pošle v 0:00 jiného pásma.

Denní sledování (Elektřina → Odběr ze sítě (Shelly Pro 3EM)):
- Přepínač Den / Měsíc / Rok: Den = sloupce po dnech za zvolený měsíc (šipky ‹ › listují měsíci), Měsíc = 12 měsíců roku, Rok = roky.
- Nahoře přehled Včera / Posl. 7 dní / Tento měsíc / Minulý měsíc a srovnání s minulým obdobím (proti loňsku srovnává jen úplné měsíce).
- Pole „Průměrná cena odběru (Kč/kWh)“: Shelly neumí VT/NT, náklady se proto počítají z jedné průměrné ceny. Měsíční odečet elektroměru s VT/NT zůstává ručně, jak byl.
- Úvodní stránka (karta Odběr podle zvoleného období), roční shrnutí a PDF mají sloupec „Shelly odběr“; CSV obsahuje řádky „Shelly den“, JSON záloha obsahuje odečty ze Shelly.

Měsíční odečet elektroměru (záložka Zadat): ve výchozím stavu se zadávají VT a NT zvlášť (dvě pole stavu, dvě ceny). Volba „Zadávat VT a NT zvlášť“ jde vypnout, pak se zadává jen celkový stav (VT + NT) a jedna průměrná cena. Z odečtů zadaných celkem lze kdykoli přejít na VT/NT: zaškrtni „Zadávat VT a NT zvlášť“ a zadej první odečet s VT a NT. Počáteční stavy VT a NT z minulého odečtu vyplň, pokud je znáš; když je necháš prázdné, VT a NT se sleduje od tohoto odečtu (spotřeba od minulého celkového odečtu se do VT/NT nezapočítá). Takový odečet je v seznamu označený „začátek VT/NT“. Návrat z VT/NT zpět na zadávání celkem už možný není. Export po měsících má sloupec „Elektroměr celkem (kWh)“.

Odběr ze sítě bez auta: na kartě Odběr ze sítě (záložka Elektřina) je volba „Odečíst nabíjení auta (z karty Auto)“. Když je zaškrtnutá, odečte se od denního odběru ze Shelly součet nabití zadaných v kartě Auto za stejný den (nejvýše tolik, kolik Shelly ten den naměřil). Platí pro kartu Shelly v záložce Elektřina i pro kartu na úvodní stránce (ta se pak jmenuje „Odběr ze sítě bez auta (Shelly)“). Report a exporty zůstávají se surovými hodnotami ze Shelly. Pokud auto nabíjíš i z FVE, je odečet nadsazený, protože Shelly měří jen odběr ze sítě.

Denní přehled odběru (záložka Elektřina, Den): dny s odběrem vyšším, než je průměr za den ve vybraném měsíci, jsou v grafu i v seznamu dnů červené (jen dny s pokrytím aspoň 12 h; průměr je ten, který se vypisuje pod grafem). V tabulce období je sloupec „Z toho auto“ (kolik z odběru připadá na nabíjení auta zadané v kartě Auto za stejný den, nejvýše tolik, kolik Shelly ten den naměřil) a pod grafem řádek „Z toho nabíjení auta“ s podílem v %. Při zaškrtnuté volbě „Odečíst nabíjení auta“ se sloupec jmenuje „Odečteno auto“ a červené dny se určují podle odběru bez auta.

Úvodní stránka: pořadí karet je Odběr ze sítě (Shelly) → Nabíjení auta → Vyrobeno → Dokoupeno → Celková spotřeba ohřev TUV (výroba FVE + dokup ze sítě z týdenních odečtů FVE, s podílem FVE). Karta Odběr ze sítě se zobrazí jen tehdy, když jsou k dispozici data ze Shelly.

Grafy (výroba FVE, spotřeba elektroměru, nabíjení auta, odběr ze Shelly): klepnutím na sloupec se pod grafem zobrazí hodnota daného měsíce (u Shelly dne nebo roku) a sloupec se zvýrazní. V denním grafu Shelly lze po sloupcích táhnout prstem.

Přetok do sítě se v aplikaci nezobrazuje (karta Odběr ze sítě, Úvod, report ani exporty ho nemají). Skript ve Shelly ho dál posílá do Firebase, aplikace ho ale nepoužívá, takže skript ani pravidla měnit nemusíš.



## Verze 6 – rozpad celkové spotřeby
Přidán dynamický prstencový graf rozdělující energii na spotřebu domácnosti, ohřev TUV (FVE + síť) a nabíjení auta. Výpočet domácnosti vychází ze spotřeby elektroměru po odečtení dokupu pro TUV a energie na nabíjení auta.


## Verze 8 – oprava navigace
Opravena inicializace grafu celkové spotřeby: při prvním vykreslení se nepoužívají data Shelly před inicializací modulu. Tím se zabrání chybě JavaScriptu, která blokovala připojení obsluhy hlavních záložek. Po inicializaci Shelly se graf znovu přepočítá z dostupných dat.


## Verze 9 – sjednocení barev grafu celkové spotřeby
Barvy domácnosti (modrá), ohřevu TUV (oranžová) a nabíjení auta (fialová) jsou nyní pevně definované nezávisle na barevném motivu aplikace. Legenda i výseče používají shodné barvy.
