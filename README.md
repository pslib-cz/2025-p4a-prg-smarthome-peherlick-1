# Smart Sleep & Wake Reward System

## Přehled

Tento projekt představuje IoT systém postavený nad Home Assistantem, který sleduje spánek uživatele a zároveň motivuje k rychlému rannímu vstávání pomocí fyzické odměny.

Systém kombinuje data z chytrých hodinek (WearOS) a vlastního hardwaru založeného na mikrokontroleru ESP32. Veškerá logika běží lokálně v Home Assistantu.

## Funkce

* Sledování spánku na základě dat o srdečním tepu z chytrých hodinek
* Ukládání délky spánku do Home Assistantu
* Manuální spuštění režimu „jdu spát“
* Měření času, za jak dlouho uživatel vstane po zazvonění budíku
* Detekce přítomnosti v posteli pomocí tlakového senzoru (FSR)
* Fyzická odměna – odemknutí krabičky při splnění podmínky

## Princip fungování

1. Uživatel večer aktivuje režim spánku (ručně).
2. Home Assistant zaznamenává průběh spánku pomocí dat z hodinek.
3. Ráno se spustí budík a začne se měřit čas.
4. Senzor (FSR) detekuje, kdy uživatel opustí postel.
5. Pokud uživatel vstane včas, ESP32 odemkne krabičku se sladkostmi.
6. Pokud ne, krabička zůstane zamčená.

## Použité komponenty

### Řídicí a komunikační prvky

* Raspberry Pi 4 - 1x
* ESP32 vývojová deska – 2×
* Chytré hodinky s WearOS (konkrétní model bude upřesněn)

### Senzory

* FSR (Force Sensitive Resistor) pásek – 1×

### Akční členy

* 5V solenoidový zámek – 1×
* 1-kanálový 5V relé modul – 1×
* Aktivní bzučák (3.3V) – 1×

### Zobrazování

* OLED I2C displej (0.96" nebo 1.3") – 1×

### Napájení

* 5V napájecí zdroj (min. 2A) – 1×
* USB nabíječky + kabely – 2×

### Elektronické součástky

* Rezistory (10k Ohm, sada) – 1×
* Usměrňovací dioda 1N4007 – 1×

### Propojovací materiál

* Nepájivé pole (breadboard) – 2×
* Dupont kabely (samec-samec, samec-samice, samice-samice) – svazky
* WAGO svorky 221 (3pin, 5pin) – dle potřeby
* Adaptér DC konektor 5.5/2.1mm na svorkovnici, female - 1x

### Mechanická část

* Krabička s panty a víkem – 1×
* Plastová instalační krabička na elektroniku – 1×
