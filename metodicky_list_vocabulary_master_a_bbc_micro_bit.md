# Metodický list pro robotickou pomůcku: BBC micro:bit jako herní ovladač pro Vocabulary Master

| Položka | Specifikace |
| :--- | :--- |
| **Název aktivity** | Vocabulary Master & BBC micro:bit – tvorba fyzického kvízového ovladače a práce se strukturovanými daty (CSV) |
| **Předmět / Kurz** | Informatika / Robotika (KTE/ROB@) |
| **Cílová skupina** | 8.–9. ročník ZŠ / odpovídající ročníky víceletých gymnázií (úroveň AJ B1–B2) |
| **Časová dotace** | 45 minut (1 vyučovací hodina) |
| **Mezipředmětové vazby** | Informatika (robotika, práce s daty) + Anglický jazyk (CLIL) + přírodní a společenské vědy (fyzika, biologie, ekologie, ekonomika, historie) |

---

## Zařazení aktivity do RVP
Aktivita vychází z revidovaného Rámcového vzdělávacího programu pro základní vzdělávání ([RVP ZV 2021](https://www.edu.cz/wp-content/uploads/2021/07/RVP-ZV-2021-zmeny.pdf)):

* **Vzdělávací oblast:** Informatika (2. stupeň ZŠ)
  * *Tematické okruhy:* Data, informace a modelování; Algoritmizace a programování; Informační systémy; Digitální technologie (fyzické programování / Physical Computing).
* **Mezipředmětový přesah:** Jazyk a jazyková komunikace – Cizí jazyk (Anglický jazyk).
* **Průřezová témata:** Environmentální výchova, Osobnostní a sociální výchova, Mediální výchova (tematické okruhy kontextových vět v bance úloh).

---

## Očekávané výstupy aktivity dle RVP
**Informatika a robotika (2. stupeň ZŠ):**
* Žák navrhne, sestaví a naprogramuje jednoduché interaktivní zařízení (ovladač na bázi **BBC micro:bit**), které reaguje na vstupy z tlačítek či dotykových pinů a vysílá signály do počítače.
* Žák popíše princip komunikace mezi hardwarem (mikrokontrolér) a softwarem (výuková aplikace v Pythonu) na úrovni vstupů, zpracování a výstupů.
* Žák pracuje se strukturovaným datovým souborem (`CSV`), doplňuje nové záznamy při dodržení stanovené syntaxe (oddělovače, kódování) a ověřuje jejich správnost přímo v běžícím programu.
* Žák testuje propojený systém (hardware + software), diagnostikuje chyby v zapojení, programu i datovém souboru a samostatně je odstraňuje.

**Anglický jazyk (přesah CLIL):**
* Žák analyzuje význam anglického slova v kontextu odborné či faktické věty a rozlišuje sémanticky vhodná synonyma od nevhodných distraktorů.
* Žák formuluje jednoznačnou anglickou kontextovou větu, která logicky vymezuje pouze cílový význam.

---

## Cílené dimenze informatického myšlení
* **Dekompozice:** Rozklad komplexního interaktivního systému na tři spolupracující vrstvy – hardwarový vstup (BBC micro:bit), aplikační logiku (Python / Pygame) a datovou vrstvu (`otazky.csv`).
* **Abstrakce:** Mapování fyzických událostí (stisk tlačítka, dotyk loga, sepnutí pinu) na abstraktní logické signály (`A`, `B`, `C`, `D`) a ukládání různorodých školních témat do jednotné datové šablony.
* **Rozpoznávání vzorů a generalizace:** Pochopení principu dynamického zásobníku úloh (*Item Banking*) a fixní bodové kalibrace ($3 \times 1 + 3 \times 2 + 3 \times 3 = 18$ bodů), která zajišťuje srovnatelnost výsledků napříč pokusy.
* **Algoritmizace:** Návrh událostmi řízeného programu pro micro:bit (reakce na vstup $\rightarrow$ vizuální odezva na LED matici $\rightarrow$ odeslání znaku po sériové lince) a pochopení algoritmu losování kvízových otázek.
* **Evaluace a ladění (Debugging):** Ověřování odezvy fyzického ovladače v reálném čase, odstraňování syntaktických chyb v CSV (oddělovače) i sémantických chyb (nejednoznačnost věty).

---

## Další vzdělávací cíle aktivity
* **Kognitivní cíl:** Žák vysvětlí princip přenosu událostí z mikrokontroléru do desktopové aplikace, rozliší statický test od dynamického *Item Bankingu* a správně uplatní anglickou slovní zásobu úrovně B1–B2 v mezipředmětovém kontextu.
* **Psychomotorický cíl:** Žák bezpečně zapojí BBC micro:bit k počítači (případně propojí dotykové piny pomocí krokosvorek), nahraje program do desky, obsluhuje aplikaci vlastním fyzickým ovladačem a edituje datový soubor `otazky.csv`.
* **Afektivní cíl:** Žák rozvíjí vnitřní motivaci k učení prostřednictvím gamifikace (překonávání vlastního rekordu v osobní historii pokusů), spolupracuje při vzájemném testování ovladačů a úloh a dbá na přesnost při práci s hardwarem i daty.

---

## Technologické a materiální zajištění
* **Hardware:**
  * Žákovské počítače / notebooky s OS Windows (1 stanice na žáka nebo dvojici), učitelský PC s dataprojektorem.
  * **BBC micro:bit (ideálně v2 s dotykovým logem)** + micro-USB datový kabel (1 sada na dvojici).
  * *Volitelné rozšíření:* 4 krokosvorky a vodivý materiál (např. alobal, měděná páska nebo modelína) pro výrobu vlastních velkých kvízových tlačítek připojených na piny `P0`, `P1`, `P2` a `GND`.
* **Software:**
  * Python 3.12 s nainstalovanou knihovnou `pygame` (případně `pygame-ce`).
  * Výuková aplikace **Vocabulary Master** (`main.py`, soubory `otazky.csv` a `zebricek.csv`).
  * Vývojové prostředí pro BBC micro:bit: **Microsoft MakeCode** (webový prohlížeč) nebo Python Editor.
  * Jednoduchý sériový můstek (např. krátký skript v Pythonu s knihovnou `pyserial` a `pynput` nebo rozšíření pro převod sériového vstupu z micro:bitu na emulaci stisku kláves `A`, `B`, `C`, `D`), případně Bluetooth HID profil.
  * Textový editor s podporou UTF-8 (Notepad++, VS Code nebo PyCharm) pro úpravu souboru `otazky.csv`.

---

## Průvodce aktivitou
Aplikace **Vocabulary Master** je desktopová didaktická hra naprogramovaná v jazyce Python (`pygame`). Využívá externí databázi `otazky.csv` se **45 tematickými okruhy** (135 kontextových vět) rozdělenými do 3 úrovní obtížnosti. Při každé nové hře algoritmus vylosuje unikátní sadu **9 otázek** (celkem fixně 18 bodů) a dynamicky k nim namíchá jedno správné synonymum a tři distraktory.

Aplikace nativně podporuje duální ovládání – kromě myši reaguje přímo na stisk kláves **`A`, `B`, `C`, `D`** (nebo `1–4`). Díky tomu lze **BBC micro:bit** bez jakéhokoliv zásahu do jádra hry proměnit ve fyzický kvízový ovladač:

| Fyzický vstup na BBC micro:bit (v2) | Zobrazení na LED matici | Odeslaný signál do PC | Akce ve Vocabulary Master |
| :--- | :---: | :---: | :--- |
| Stisk tlačítka **A** | `A` | `A` | Volba 1. možnosti (A) |
| Stisk tlačítka **B** | `B` | `B` | Volba 2. možnosti (B) |
| Dotyk **loga** (nebo pin `P0`) | `C` | `C` | Volba 3. možnosti (C) |
| Současný stisk **A + B** (nebo pin `P1`) | `D` | `D` | Volba 4. možnosti (D) |

**Praktické pokyny pro učitele před hodinou:**
* Ověřit funkčnost USB datových kabelů (některé kabely jsou pouze nabíjecí a nepřenášejí data) a dostupnost Pythonu 3.12 s `pygame`.
* Při editaci `otazky.csv` upozornit žáky, aby nové řádky **vždy přidávali na konec souboru** a nemazali původní okruhy (program obsahuje pojistku integrity: při počtu pod 45 okruhů obnoví výchozí databázi).
* Připomenout přesnou syntaxi oddělovačů v `otazky.csv`: středník `;` odděluje 5 sloupců, čárka `,` odděluje slova, svislítko `|` odděluje věty a `____` označuje doplňované slovo.

---

## Popis aktivity

### 1. Úvod (5 min)
Učitel zahájí hodinu otázkou: *„Jak fungují kvízová tlačítka v televizních soutěžích a proč nestačí jen obyčejná klávesnice?“* Krátce naváže na didaktický problém statických kvízů (mechanické zapamatování pozice správné odpovědi) a představí cíl hodiny: propojit svět fyzického programování (**BBC micro:bit**) s dynamickou výukovou aplikací **Vocabulary Master** a naučit se upravovat její datovou vrstvu.

### 2. Instruktáž (10 min)
Učitel na projektoru demonstruje dvě klíčové části systému:
1. **Ukázka aplikace Vocabulary Master:** Zadání profilu (vysvětlení sanitizace vstupu – blokace středníku `;`), průběh jedné kvízové otázky s časomírou a ukázka sekce *Moje historie pokusů* (ukotvení nejlepšího výsledku na 1. řádek).
2. **Propojení s BBC micro:bit:** Učitel ukáže jednoduchou blokovou logiku v prostředí MakeCode (událost *při stisku tlačítka* $\rightarrow$ *zobraz znak na LED* $\rightarrow$ *zapiš řádek přes sériový port*).
3. **Ukázka datového souboru `otazky.csv`:** Vysvětlení struktury jednoho řádku a pravidla jednoznačného kontextu:
   ```text
   Fyzika / Teplota;freezing, cold, icy;boiling, hot, warm, tropical, burning;1;Water turns into solid ice when it becomes ____.|Put on your winter coat, it is ____ outside!
   ```

### 3. Vlastní aktivita žáka (22 min)
Žáci pracují ve dvojicích (role: *hardwarový inženýr* a *datový analytik*, role si v polovině prohodí) ve třech navazujících krocích:

* **Fáze A – Programování ovladače BBC micro:bit (8 min):**
  * Žáci v prostředí MakeCode vytvoří program, který po stisku tlačítka `A`, `B`, dotykového loga (`C`) a kombinace `A+B` (`D`) rozsvítí odpovídající písmeno na LED matici a odešle znak přes USB sériovou komunikaci do počítače.
  * Program nahrají (`.hex`) do micro:bitu a otestují, že při každém vstupu reaguje správná LED ikona.
  * *Volitelně:* Dvojice si pomocí krokosvorek a alobalu vyrobí vlastní externí kvízové plošky.
* **Fáze B – Testování v aplikaci Vocabulary Master (6 min):**
  * Žáci spustí `Vocabulary Master`, zadají jméno svého týmu a odehrají 1–2 kompletní kola (9 otázek) výhradně pomocí svého fyzického ovladače z micro:bitu.
  * V sekci *Moje historie pokusů* ověří, jak aplikace vyhodnotila jejich skóre a čas.
* **Fáze C – Rozšíření databáze úloh a ladění (8 min):**
  * Žáci otevřou soubor `otazky.csv` a na jeho konec přidají **2 vlastní nové okruhy** (např. z robotiky, fyziky nebo IT v angličtině – jeden za 1 bod, jeden za 2 nebo 3 body).
  * Soubor uloží, v aplikaci kliknou na *Nová Hra* (aplikace dynamicky přenačte CSV bez nutnosti restartu) a ověří, že nevznikla syntaktická chyba.

### 4. Závěr (8 min)
* **Vzájemné testování (Peer Review):** Dvojice si vymění místa u počítačů, vyzkouší ergonomii a funkčnost cizího micro:bit ovladače a zkontrolují nově přidané řádky v `otazky.csv` (zda jsou věty fakticky jednoznačné).
* **Společná reflexe:** Učitel uzavře hodinu krátkou diskusí:
  * *Jaké potíže nastaly při propojování micro:bitu s aplikací (např. prodleva, nechtěný dvojklik)?*
  * *Proč aplikace využívá neblokující časovač (700 ms přechod), když do ní přicházejí rychlé stisky z fyzického tlačítka?*
  * *Jaké další senzory micro:bitu (např. akcelerometr / zatřesení pro přeskočení nebo nápovědu) by šlo v budoucnu přidat?*

---

## Příloha: Ukázka logiky pro BBC micro:bit (MicroPython)
Pro rychlou orientaci učitele i žáků – níže je minimální kód pro BBC micro:bit v2, který odesílá znaky `A`, `B`, `C`, `D` po sériové lince USB a zároveň dává uživateli okamžitou vizuální odezvu na $5 \times 5$ LED matici:

```python
from microbit import *

while True:
    if button_a.is_pressed() and button_b.is_pressed():
        display.show("D")
        print("D")
        sleep(350)
    elif button_a.was_pressed():
        display.show("A")
        print("A")
        sleep(200)
    elif button_b.was_pressed():
        display.show("B")
        print("B")
        sleep(200)
    elif pin_logo.is_touched():
        display.show("C")
        print("C")
        sleep(300)
```
