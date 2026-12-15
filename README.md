# SP2DDCS

Eksperymentalny tryb cyfrowy **DQPSK 125 Bd** dla krótkofalowców, z własnym programem do odbioru i nadawania. Układ okna zbliżony do programów do trybów slotowych. Projekt niezależny, niezwiązany z WSJT-X.

> **Status:** wersja eksperymentalna. Modem sprawdzono w symulacji. Przed użyciem w eterze przetestuj program na sztucznym obciążeniu.

## Tryb

- Różnicowa QPSK, 125 Bd, filtr RRC (α = 0,35), pasmo ok. 170 Hz
- Ramka: 28 znaków ASCII, CRC-16, kod splotowy K=7 R=1/2, przeplot
- Slot 5 s (UTC), transmisja ok. 2,3 s
- W symulacji dekoduje do ok. −8 dB SNR (2500 Hz), czyli mniej czuły niż FT8

## Funkcje

**Odbiór**
- Wodospad 0–3000 Hz (niebieski → żółty → czerwony); klik ustawia Rx i Tx, prawy klik tylko Rx
- Dekodowanie wielu stacji naraz: SNR, DT, częstotliwość
- Dwie listy: aktywność w paśmie i częstotliwość odbioru, z kolorami CQ i wywołań do Ciebie
- Dwuklik na stacji wypełnia znak, raport, częstotliwość i parzystość slotu

**Nadawanie**
- Gotowe wiadomości Tx1–Tx6, autosekwencja QSO, ton Tune, regulacja mocy audio
- Zabezpieczenia: Halt Tx, wyłączenie po 20 transmisjach, zwolnienie PTT przy błędzie i zamknięciu

**Log**
- Zapis do ADIF po RR73/73 lub ręcznie

**Radio**
- Odczyt i zmiana częstotliwości przez CAT, lista pasm 160–6 m z przełączaniem radia i trybu DATA
- S-metr (Yaesu, Icom)
- Ustawienia w stylu WSJT-X: port, prędkość, handshake, DTR/RTS, PTT (CAT/DTR/RTS/VOX), Fake It, Test CAT i Test PTT
- Wybór karty dźwiękowej, wskaźnik poziomu, zapamiętywanie ustawień

## Radia z kartą USB

Yaesu FT-710, FTDX10, FTDX101D/MP, FT-991A, FTX-1; Icom IC-7300, IC-7300MK2, IC-7610, IC-705, IC-9700, IC-7100; Kenwood TS-590SG, TS-890S; Elecraft K4.
Komendy dla marek innych niż Yaesu wymagają weryfikacji na sprzęcie.

## Instalacja

Windows: pobierz `SP2DDCS.exe` z zakładki **Releases**. Nie trzeba instalować Pythona ani bibliotek. Do pracy z radiem potrzebny jest sterownik producenta (port COM).
Ze źródeł: uruchom `build.bat`.

## Przepisy

Tryb jest jawny i nieszyfrowany. Podawaj znak wywoławczy i przestrzegaj planu pasm IARU oraz polskich przepisów.

## Licencja

(wybierz licencję, np. MIT)
