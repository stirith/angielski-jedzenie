# English – jedzenie (Food)

PWA do nauki 38 słówek angielskich o jedzeniu (z dwóch kartek od nauczyciela). Kopia aplikacji `angielski-unit1`
z nowymi słówkami. Bez serwera i bez kont, wszystko w przeglądarce (`localStorage`).

- **38 słówek w jednej liście, bez kategorii** (`START_DECKS` w `app.js`) – fiszki i testy zawsze ze wszystkich naraz.
- **Fiszki** (PL→EN, EN→PL albo mieszane) i **Test** (wybór z 3, wpisywanie albo mix – w Ustawieniach).
- **Test: jak to się pisze?** – zawsze po polsku → wpisz po angielsku, każde słówko raz, na końcu wynik i lista błędów
  z tym, co zostało wpisane.
- **Pisz tylko błędne** – po teście pisowni na ekranie głównym pojawia się przycisk z liczbą błędnych słówek. Test z nich
  zostawia tylko te, które znów są źle (38 → 15 → 10 → …). Pełny test pisowni ustawia listę od nowa. Bezbłędny test ją czyści
  i przycisk znika (`state.spellWrong` w `localStorage`).
- **Posłuchaj i napisz** – dyktando: słówko czytane po angielsku (głos en-GB), trzeba je wpisać.
- Przy wpisywaniu wielkie litery i spacje nie są błędem; `yoghurt` i `yogurt` są dobre.
- **Bez podziału na dni**: wszystkie 38 słówek od razu. Na ekranie głównym licznik do kartkówki (17.12.2026, zmiana
  w Ustawieniach) i ile słówek już umiesz. Kod planu „Dzisiaj” z wersji unit1 został, ale nie jest pokazywany.
- Pole `de` w kodzie oznacza słówko obce (tu: angielskie) – nazwa została z wersji niemieckiej.

## Uruchomienie lokalne

```sh
python3 -m http.server 8765
```

## Instalacja na iPhonie

Adres: https://stirith.github.io/angielski-jedzenie/ → w Safari
**Udostępnij → Do ekranu początkowego**. Działa offline. Service worker pobiera najpierw z sieci (nowa wersja od razu), offline – z pamięci.
