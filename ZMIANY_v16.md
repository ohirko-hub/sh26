# SH26 v16 – zmiany (28.11.2026)

## Wygląd (tylko warstwa wizualna)
- Styl „FAST premium automotive”: granat #0B1F4B, ciemne tło #070F26, akcent #E0115F, biały tekst.
- Nagłówek, karty dostawców i prezentacja z delikatnym gradientem i ukośnymi pasami nawiązującymi do logo FAST.
- Mniej ramek: zakładki bez obramowań, aktywna zakładka w gradiencie akcentu.
- Tryb jasny i ciemny działają jak wcześniej (karty jasne w trybie jasnym, granatowe nagłówki zawsze).

## Prezentacja
- Slajd 2: jedna wspólna grafika pojazdów (Vans · Europe: Partner, Kangoo, Trafic, Ducato, Daily, Sprinter, Transit, Master; Pick-ups · Latin America: Hilux, Strada, Ranger, Saveiro, S10) z podpisem „Representative models of our LCV range”.
- Animacje skrócone do ok. 0,45 s, liczniki do 0,6 s; zdjęcie tła na okładce bez powiększania.
- Każdy slajd dopasowuje się do ekranu: iPhone pionowo i poziomo, iPad, komputer.

## Bez zmian
Dane dostawców, harmonogram, mapy hal, szyfrowanie, notatki, zdjęcia, nagrania, eksport ZIP, treści i liczby w prezentacji, autoodtwarzanie i ręczne przełączanie.

## Technicznie
- Cache service workera: sh26-2026-11-28-v16e (telefon pobierze nową wersję po ponownym otwarciu aplikacji).
- Usunięte nieużywane pliki: p/lcv1.jpg, p/lcv2.jpg, p/pick.jpg; dodany p/lcvsel.jpg.

## Sprawdzone
Zakładki Lista, Mapa, karta dostawcy, Bilet, Prezentacja; pełny ekran pionowo (390×844), poziomo (844×390), iPad (1024×768); start bez internetu po pierwszym wczytaniu; brak błędów JavaScript.

## Do sprawdzenia na iPhonie
Grafika pojazdów jest wygenerowana przez AI – detale (przody, logo) mogą odbiegać od aktualnych generacji; docelowo podmienić na zdjęcia producentów.

## Poprawka v16d
- Slajd 1 i 15: grafiki „One brand… Shanghai 2026” i „Let’s grow together… Shanghai 2026”.
- Slajd 2 mieści się na pełnym ekranie komputera (grafika dopasowana do wysokości).

## Poprawka v16e – responsywność slajdów 1, 2 i 15
- Slajdy 1 i 15: osobny układ pionowy (logo, nagłówki i tłumaczenia jako tekst HTML, auta i panorama Szanghaju jako osobne grafiki) – wypełnia cały ekran telefonu w pionie. W poziomie pełna grafika bez przycinania.
- Slajd 2: w poziomie tekst po lewej, grafika pojazdów po prawej na pełną wysokość; w pionie grafika pod tekstem.
- Autoodtwarzanie: przyciski nawigacji przygaszone, wracają po dotknięciu.
- Testy: iPhone 390×664 pion i 844×390 poziom, iPad 820×1180 i 1180×820, laptop 1366×768; offline; brak błędów JS.
