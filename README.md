# Gotronik ATmega32A Studio

Desktopový emulátor vývojové desky **Gotronik AVR ATmega32 v2 (ELEK-055)** pro Windows.

Tento repozitář slouží pouze pro zveřejňování **Releases** (stažení aplikace). Zdrojový kód je soukromý.

- **Stažení:** záložka [Releases](../../releases/latest)
- **Web a ukázky:** [jakubkrejcir.cz/projects/atmega32a-emulator.html](https://www.jakubkrejcir.cz/projects/atmega32a-emulator.html)

## Funkce
- Lokální překlad C++ přes `avr-g++` (Microchip Studio / AVR-GCC) do `.hex` a běh jádra `avr8js` (ATmega32A, 16 MHz)
- Periferie desky ELEK-055 v2 (`PORTA`–`PORTD`, 8× LED, 8× tlačítko, LCD 2×16 HD44780, 4× 7-seg, 4 trimry + `Vref`, bzučák, ULN2803A, DS1820)
- Volné zapojování vodičů po pinu nebo 8pinové sběrnici a přidatelná klávesnice 4×4
- Monaco editor s našeptávačem registrů a bitů ATmega32A
- Breakpointy, krokování, živý výpis registrů, logický analyzátor a UART terminál
- Vestavěná česká AVR Wiki (15 kapitol), kurz (16 lekcí s kvízy) a 8 hotových příkladů
- Ukládání projektu v jednom souboru `.g32proj`
- Volitelné AI Studio (ve výchozím nastavení vypnuté)

## Požadavky a spuštění
- **OS:** Windows 10 / 11 (64-bit)
- **Překladač:** lokální `avr-g++` (Microchip Studio / AVR-GCC)
- Stačí stáhnout nejnovější verzi ze záložky **Releases**, rozbalit a spustit. Pokud aplikace `avr-g++` nenajde sama, stačí vybrat složku `bin`.

## Odkazy
- [Dokumentace desky (gotronik.pl)](https://www.gotronik.pl/modul-uruchomieniowy-avr-atmega32-wersja-2-p-572.html)
