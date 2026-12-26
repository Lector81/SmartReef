# 🐠 SmartReef

**Sterownik akwarium morskiego na ESP32, zintegrowany z systemem [SUPLA](https://www.supla.org).**

![Wersja](https://img.shields.io/badge/wersja-1.0-00d151)
![Platforma](https://img.shields.io/badge/platforma-ESP32-blue)
![SUPLA](https://img.shields.io/badge/SUPLA-kompatybilny-00d151)
![Arduino](https://img.shields.io/badge/Arduino-IDE-00979D)

SmartReef pilnuje temperatury wody, steruje oświetleniem według harmonogramu i chłodzi pokrywę z lampami. Obsługujesz go z aplikacji SUPLA, a szczegóły ustawiasz na stronie WWW urządzenia, bez zmian w kodzie.

## Funkcje

- **Chłodzenie wody:** termostat w zakresie 20–30°C, domyślnie ustawiony na 25,5°C.
- **Sceny świetlne:** cztery sceny przełączane programem tygodniowym, od nocnych diod LED po pełne oświetlenie.
- **Chłodzenie pokrywy:** włącza się razem z wybranymi lampami lub po przekroczeniu zadanej temperatury.
- **Pomiar temperatury** wody i pokrywy czujnikami DS18B20.
- **Powiadomienia SUPLA:** o chłodzeniu wody, chłodzeniu pokrywy i błędach czujników, każde włączane osobno.
- **Aktualizacja przez przeglądarkę**, bez podłączania kabla.

## Sprzęt

- płytka ESP32 z 4 MB pamięci flash i przekaźnikami wyzwalanymi stanem wysokim
- 2 czujniki temperatury DS18B20 na wspólnej linii OneWire, z rezystorem podciągającym 4,7 kΩ

### Wyprowadzenia

| GPIO | Funkcja |
|:---:|---|
| 27 | Chłodzenie wody |
| 14 | Chłodzenie pokrywy |
| 26 | LED nocne |
| 32 | Świetlówka Blue Plus 1 |
| 25 | Świetlówka Blue Plus 2 |
| 33 | Świetlówka Coral Plus |
| 12 | Dodatkowe oświetlenie |
| 1 | Czujniki DS18B20 (OneWire) |
| 23 | Dioda stanu |
| 0 | Przycisk konfiguracji SUPLA |

> <img src="docs/informacja.svg" alt="Informacja" height="24">
>
> GPIO 1 to także linia TX portu szeregowego. Na czas wgrywania programu kablem odłącz czujniki DS18B20.

> <img src="docs/ostrzezenie.svg" alt="Ostrzeżenie" height="24">
>
> Oświetlenie i chłodzenie są zasilane napięciem sieciowym i pracują w pobliżu wody. Instalację powinien wykonać uprawniony elektryk, z wyłącznikiem różnicowoprądowym i odpowiednią obudową.

## Kanały w SUPLA

| Nr | Kanał |
|:---:|---|
| 0 | Chłodzenie wody (termostat) |
| 1 | Temperatura: woda |
| 2 | Temperatura: pokrywa |
| 3 | Chłodzenie pokrywy |
| 4 | LED nocne |
| 5 | Blue Plus 1 |
| 6 | Blue Plus 2 |
| 7 | Coral Plus |
| 8 | Dodatkowe oświetlenie |
| 9 | Harmonogram oświetlania |

## Sceny świetlne

Światłem steruje program tygodniowy kanału **Chłodzenie wody**. Gdy kanał **Harmonogram oświetlania** jest włączony, nastawa chłodzenia w bieżącym programie wybiera scenę:

| Nastawa | LED nocne | Dodatkowe | Blue Plus 1 i 2 | Coral Plus |
|:---:|:---:|:---:|:---:|:---:|
| **20,0°C** | ✅ | – | – | – |
| **21,0°C** | – | ✅ | – | – |
| **22,0°C** | – | ✅ | ✅ | – |
| **23,0°C** | – | ✅ | ✅ | ✅ |
| inna | – | – | – | – |

Po wyłączeniu kanału **Harmonogram oświetlania** lampami sterujesz ręcznie.

> <img src="docs/wazne.svg" alt="Ważne" height="24">
>
> Nastawy scen to umowne kody. Jeśli jednak termostat pracuje w trybie tygodniowym, ta sama wartość jest też zadaną temperaturą wody. Aby utrzymywać stałą temperaturę, zostaw termostat w trybie ręcznym.

## Instalacja

### Gotowy firmware

W katalogu [`firmware`](firmware) są dwa pliki:

| Plik | Zastosowanie |
|---|---|
| `SmartReef-v1.0-full.bin` | pierwsze wgranie kablem USB, od adresu `0x0` |
| `SmartReef-v1.0.bin` | aktualizacja przez przeglądarkę, pod adresem `/update` |

Pierwsze wgranie za pomocą [esptool](https://github.com/espressif/esptool):

```bash
esptool --chip esp32 write_flash 0x0 firmware/SmartReef-v1.0-full.bin
```

> <img src="docs/uwaga.svg" alt="Uwaga" height="24">
>
> Plik `full` nadpisuje całą pamięć, także zapisane ustawienia. Do aktualizacji działającego sterownika używaj pliku bez `full` w nazwie.

### Samodzielna kompilacja

1. Zainstaluj w Arduino IDE obsługę płytek **esp32** (projekt kompilowano na wersji 3.3.10).
2. Dodaj biblioteki **SuplaDevice**, **OneWire** i **DallasTemperature**.
3. Umieść `SmartReef.ino` i `HTTPUpdateServer.h` w katalogu o nazwie `SmartReef`.
4. Wybierz płytkę **ESP32 Dev Module** i schemat partycji **Minimal SPIFFS (1.9MB APP with OTA/128KB SPIFFS)**.
5. Skompiluj i wgraj program.

## Pierwsze uruchomienie

1. Po wgraniu urządzenie uruchomi się w trybie konfiguracji i utworzy własną sieć Wi-Fi.
2. Połącz się z tą siecią i otwórz `http://192.168.4.1`.
3. Podaj dane swojej sieci Wi-Fi oraz serwer i adres e-mail konta SUPLA.
4. Włącz w SUPLA dodawanie nowych urządzeń i zapisz ustawienia.
5. Otwórz `http://<adres-ip-urządzenia>/smartreef`, przypisz czujniki i ustaw chłodzenie pokrywy oraz powiadomienia.

## Bezpieczeństwo sieci

Strony `/smartreef` i `/update` nie wymagają logowania. Używaj sterownika w zaufanej sieci lokalnej i nie przekierowuj do niego portów z internetu. Zdalny dostęp zapewnia aplikacja SUPLA.

## Struktura repozytorium

```
SmartReef/
├── SmartReef.ino          # główny program
├── HTTPUpdateServer.h     # strona aktualizacji firmware
├── docs/                  # grafiki do README
└── firmware/              # gotowe pliki do wgrania
```

## Zobacz też

[**SmartPool**](https://github.com/Lector81/SmartPool): sterownik basenu dla SUPLA.

## Wsparcie projektu

SmartReef jest darmowy. Jeśli Ci się przydaje i chcesz wesprzeć jego rozwój, możesz przekazać dowolną darowiznę:

* [PayPal](https://www.paypal.com/paypalme/Lector)
* [buycoffee.to](https://buycoffee.to/lector)

Darowizna jest dobrowolna i niczego nie odblokowuje: wszystkie funkcje są dostępne dla każdego. Dziękuję!
