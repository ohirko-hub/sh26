# SH26 – wersja v18 (28.11.2026)

Punkt wyjścia: v17 (cache `sh26-2026-11-28-v17`). Nowa wersja: cache `sh26-2026-11-28-v18`.
Kopia bezpieczeństwa poprzedniej wersji: `SH26_v17_KOPIA_BEZPIECZENSTWA.zip`.

## Co zmieniono

**Prezentacja (zakładka „Prezent.”)**
- Nowa prezentacja internetowa 17 slajdów 1:1 z treścią V3 (EN / 中文 / PL), zbudowana z elementów HTML/CSS. Teksty, liczby, wykresy, tabele i karty są prawdziwym tekstem, nie obrazkami. Stara 15-slajdowa wersja została usunięta z aplikacji (zostaje w generatorze jako `prez_v16.py`).
- Kolory V3: granat #0D1934, karty #142746, linie #2A4263, róż FAST #E60959, żółty LATAM #FFD338, tekst #F5F7FC / #B5C4DA / #E4ECFA. Na każdym slajdzie jest różowy pasek z lewej, jak w V3.
- Logo: przezroczysty plik `p3/logo.png` od Andrzeja, bez prostokąta, cieni i poświaty, w stałym miejscu i rozmiarze.
- Grafiki: auta z V3 (PNG z przezroczystością), mapa z oceanem przebarwionym na #0D1934, pasy z 13 modelami na slajdzie 2 z miękkim wygaszeniem tylko na bokach (podpisy modeli są czytelne).
- Układy:
  - laptop / iPad poziomo: panorama, bez przewijania;
  - iPad pionowo: osobny układ z większym tekstem;
  - iPhone pionowo i poziomo: układ jednokolumnowy lub zwarty, (zastąpione w v18b – bez przewijania).
- Sterowanie:
  - przesuwanie palcem, strzałki, spacja, PageUp/PageDown, Home/End, Esc (zamyka pełny ekran);
  - po obrocie urządzenia zostaje ten sam slajd;
  - „▶ Odtwórz” uruchamia pełny ekran, ukrywa przyciski i zatrzymuje się na ostatnim slajdzie;
  - dotknięcie zatrzymuje odtwarzanie.
- Czas: 5 s na slajd, 7 s na trzy gęste slajdy (7, 8, 13); razem ok. 1,5 min. Animacje wejścia trwają 350 ms.

**Cała aplikacja**
- Lokalna czcionka Noto Sans (`fonts/`, licencja OFL), bez Google Fonts i CDN. Chińskie znaki pochodzą z systemowej czcionki iOS (PingFang SC).
- Nagłówek: przezroczyste logo zamiast tekstowego „//// FAST”. Na białej wizytówce jest ciemna wersja logo.
- Wspólne zmienne kolorów V3. Nagłówki są płaskie, granatowe (bez gradientów i ukośnych pasków). Aktywna zakładka i aktywny dzień są różowe #E60959, WeChat zostaje zielony.
- Zakładki zmieszczone w jednym rzędzie na iPhonie (mniejsza czcionka 10,5 px).
- Cache offline zawiera nowe pliki `p3/` (grafiki V3) i `fonts/`.

**Bez zmian**
- Dane dostawców, harmonogram, notatki, mapy hal, bilet, szyfrowanie (AES-GCM, PBKDF2) i hasło.
- Klucze zapisu (`sh26-notes-v1`, `sh26-photos`, `sh26-pw`). Notatki, zdjęcia i nagrania z poprzedniej wersji zostają.
- Pliki PDF HQ, PDF Compact i PPTX V3 w zakładce „Pliki” są te same co w v17.


## Poprawka v18b (28.11, po uwagach Andrzeja)
- Prezentacja w aplikacji to osobna rzecz niż PDF/PPTX. Styl jest z V3, ale treść jest ułożona pod ekran, z animacjami.
- Każdy slajd mieści się na ekranie bez przewijania: iPhone pion i poziom, iPad, laptop. Jeśli treść się nie mieści, slajd jest automatycznie lekko pomniejszany (zmierzone minimum: 0,64 na iPhonie poziomo przy slajdzie 7, w pionie co najmniej 0,76).
- Nad prezentacją są duże przyciski „⛶ Pełny ekran” i „▶ Odtwórz całość”. Pasek sterowania jest dopasowany do iPhone'a.
- Slajd 5: animowana mapa jak w v17 – zbliżenie na Kraków, potem Europa, potem Ameryka Łacińska, z liniami dostaw. Kolory V3: Europa różowa, LATAM żółta, Polska biała. Legenda jest klikalna.
- Slajd 8: wykres słupkowy pokrycia dla każdego kraju (2026 / 2027 / 2028 / cel 2030) z animacją, liczniki 91%→98% i 29%→95%.
- Liczniki na $84M i +133%.
- Telefon w pionie, slajd 13: polskie tłumaczenia pojedynczych punktów są ukryte (zostają nagłówki PL), inaczej tekst byłby za mały.
- Bilet: QR podmieniony na ten z maila organizatora. Porównanie modułów kodu wyszło identyczne z poprzednim, więc kod jest ten sam.


## Poprawka v18c (28.11, uwagi z iPhone'a)
- Slajd 10: zamiast tekstu w kartach są paski porównania „auto osobowe” (szare) i „LCV” (różowe) dla przebiegu, czasu pracy i obciążenia. Etykiety „up to 4×” i „up to 8×” to proste wyliczenie z danych V3: 80k/20k km oraz 16/2 h.
- Slajd 11: dwa panele, DZIŚ (9 500 m², 12 000 miejsc paletowych, 1 000+ wysyłek dziennie, 24 h dostawa) i 2027 (20 000 m², ×2). 12 000 miejsc to stan dzisiejszy, tak jak w V3 („pallet spaces today”). Liczby miejsc paletowych po 2027 nie ma w danych, więc jej nie podałem.
- Slajd 12: karta przychodów z dynamiką: mini wykres 2024 $58M → 2025 $70M → 2026 plan $84M → „$100M soon” (przerywany słupek), +20% r/r (84/70). Słupki mają wysokość ściśle proporcjonalną do wartości, od zera (zmierzone: 32:39:47:56 px = 58:70:84:100). Wartość „$100M soon” podał Andrzej, nie ma jej w V3.

## Kontrola poufności trybu prezentacji
- Przeszukałem tekst wszystkich 17 slajdów. Nie ma w nich nazw dostawców, cen zakupu, odpowiedzi, notatek, rabatów, danych z Frankfurtu ani wytycznych dla zespołu. Słowo „price” występuje tylko w haśle „durability over the lowest price”.
- Pełny ekran zakrywa całą aplikację. Zamknięcie lub zmiana zakładki wyłącza pełny ekran i odtwarzanie.
- Uwaga: kiedy pokazujesz prezentację poza pełnym ekranem, nad slajdem widać pasek zakładek z liczbą dostawców (59). Do pokazywania dostawcy używaj „Pełny ekran” lub „▶ Odtwórz”.

## Testy (Chrome headless na Linuksie – emulacja, nie prawdziwy iPhone)
Zaliczone:
- logo załadowane, Noto Sans działa lokalnie;
- strzałka, spacja, End, Home, Esc;
- obrót 390×844 → 844×390 → 390×844 zostawia slajd 6;
- autoodtwarzanie: pełny ekran, ukryte sterowanie, stop na 17/17, pauza po dotknięciu;
- animacja 0,35 s;
- cache v18: 85 plików, w tym 21 z `p3/` i 4 czcionki;
- offline po przeładowaniu: aplikacja startuje (z zapamiętanym hasłem), wszystkie obrazy slajdów się ładują, klucze localStorage zostały te same;
- zrzuty 17 slajdów w 6 rozdzielczościach: 1366×768, 1280×720, 1180×820 (iPad poziomo), 820×1180 (iPad pionowo), 390×760 (iPhone pionowo), 844×390 (iPhone poziomo);
- brak błędów JS (jedyny 404 to favicon.ico z lokalnego serwera testowego).

Wyniki pomiarów:
- laptop i iPad poziomo: żaden slajd nie wymaga przewijania (slajd 12 – 1 px różnicy, niewidoczne);
- v18b: przewijania nie ma na żadnym slajdzie (patrz wyżej).

## Ograniczenia, które zostają
- Nie testowałem na fizycznym iPhonie ani iPadzie: Safari, dyktafon, aparat, udostępnianie, eksport ZIP, bilet, praca offline w Chinach. Trzeba to sprawdzić u siebie przed wylotem.
- Chińska czcionka na iOS to PingFang SC (systemowa), nie Noto Sans CJK. Pełny Noto CJK to ok. 16 MB, więc nie dołączałem go do aplikacji offline.
- Zdjęcia aut w V3 są wygenerowane przez AI. Nie są to zdjęcia katalogowe producentów.
- Kurs USD/CNY „średni XI 2026” w kartach to nadal szacunek, nie oficjalny kurs NBP.
- 10 dostawców z Frankfurtu, których brakowało w aplikacji, nadal nie jest dodanych (brak danych).
- Prezentacja nie ma osobnej wersji jasnej. Zawsze jest granatowa, zgodnie z V3.

## Punkt wznowienia
Generator: `build/prez3.py` (slajdy), `build/v3.css` (wzór stylu, wklejony do `tpl.html`), `build/tpl.html`, `build/app.py` (lista cache).
Budowanie:
```
python3 build/page.py build/data.json build/tpl.html out/Szanghaj_2026_dostawcy.html
python3 build/app.py <hasło> 2026-11-28-v18
```
