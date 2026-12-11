# 1. Název hry - Grid Sequence

Autor: Adam Řezáč

## 1. Herní logika
* **Počáteční stav:** Na ploše je 8 herních políček, ukazatel nejlepšího výsledku / rekordu, tlačítko pro spuštění / reset hry a informační zpráva. Sekvence je na začátku prázdná.
* **Průběh kola:** Po spuštění hry (nebo přechodu do dalšího kola) hra přidá do pole sekvence jedno nové náhodné políčko (index 0–7) a postupně všechna políčka v aktuální sekvenci rozsvítí. Během přehrávání sekvence hráč nemůže klikat.
* **Reakce na kliknutí:** Jakmile hra přepne stav na tah hráče, kliknutí na políčko ho krátce zvýrazní a zapíše do pole hráčových kliknutí. Hra zkontroluje, zda aktuální kliknutí odpovídá stejné pozici v uložené sekvenci.
* **Co se počítá:** Počítá se **rekord** (nejvyšší počet úspěšně dokončených kol / nejdelší zvládnutá sekvence).
* **Konec hry:** Pokud hráč klikne na jiné políčko, než jaké je v sekvenci na daném místě, hra končí. Na stránce se zobrazí zpráva o konci hry, případně se aktualizuje rekord, pokud hráč překonal dosavadní maximum, a zpřístupní se tlačítko pro novou hru.
* **Nová hra / Reset:** Tlačítko vynuluje pole sekvence i hráčových kliknutí a spustí hru znovu od začátku (rekord zůstává zachován).

## 2. Uživatelské rozhraní 
* **Navbar:** Horní lišta s názvem hry a navigací na sekce *Hra* a *Pravidla*; na menších displejích se sbalí do hamburger menu.
* **Sekce 1 – Úvod (Hero):** Název hry, stručné představení principu hry a rychlý odkaz na herní plochu.
* **Sekce 2 – Hra:** Horní informační řádek, mřížka 8 políček generovaná JavaScriptem a tlačítko pro novou hru / reset.
* **Sekce 3 – Pravidla:** Stručný přehled pravidel, jak se hra ovládá a kdy končí.
* **Patička:** Uvedení autora hry.
* **Responzivita na mobilu:** Mřížka políček mění počet sloupců podle šířky obrazovky (např. na mobilu 2 sloupce, na širších obrazovkách více sloupců až po 4 sloupce) a prvky se přizpůsobí tak, aby se na šířkách 375 px, 768 px i 1280 px neobjevoval vodorovný posuvník.

![Wireframe desktop](wireframe-desktop.jpg)
![Wireframe mobil](wireframe-mobil.jpg)

## 3. Assets 
* Použité obrázky budou ve složce img/.

## 4. Zdroje
* Šablony a cheetsheet podklady z repozitáře 2026_wt_chalupnicek.
* Bootstrap 6 dokumentace.
* Claude AI/Gemini AI - pude ve zdrojovém kódu zvýrazněno, na které části se potencionálně podíleli
