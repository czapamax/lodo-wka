# Lodówkowo – klikalny prototyp

Prototyp aplikacji mobilnej „Lodówkowo”: wirtualna lodówka, która pokazuje, co masz w domu, i podpowiada, co z tego ugotować.

## Jak uruchomić
Otwórz `index.html` w przeglądarce (najlepiej w trybie telefonu) albo włącz GitHub Pages:
**Settings → Pages → Branch: main / root**.

## Co działa
- Ankieta powitalna (domownicy, dieta, alergie, nielubiane) – wpływa na przepisy
- Lodówka: dodawanie, edycja, usuwanie, „zużyte”, filtr moje/wszystkie, kategorie
- Aparat: zdjęcie lodówki, skan paragonu, odczyt daty ważności; można wybrać własne zdjęcie (**samo rozpoznawanie jest symulowane**)
- 30 przepisów; składniki dopasowywane po nazwach (np. „pomidory koktajlowe” = pomidory) i przeliczane między sztukami, gramami i mililitrami
- Przepisy: najpierw kończące się produkty, filtry czasu i trudności, „możesz zrobić teraz” / „brakuje 1–2”
- Gotowanie odejmuje składniki, ocenianie, ulubione, lista zakupów jednym kliknięciem
- Planer tygodnia, licznik oszczędności (kwoty szacunkowe), domownicy
- Powiadomienia: ustawienie, ile dni przed końcem ważności alertować, testowy push (symulacja)
- Cofnij po zużyciu, wyrzuceniu, usunięciu i ugotowaniu
- Licznik oszczędności startuje od zera (przykładowe dane na życzenie)
- Premium: płatność symulowana + przełącznik testowy

Dane zapisują się tylko w przeglądarce (localStorage). „Więcej → Resetuj prototyp” przywraca dane przykładowe.


## Wersja PWA (instalowalna aplikacja)

Po uruchomieniu z adresu https (np. GitHub Pages) aplikacja:

- da się zainstalować na telefonie (Chrome: „Zainstaluj aplikację”, iPhone: Safari → Udostępnij → „Do ekranu początkowego”),
- działa offline (service worker, `sw.js`),
- używa prawdziwego aparatu i **skanuje kody kreskowe** (EAN-13/8, UPC; biblioteka ZXing w `vendor/`, licencja MIT),
- wysyła powiadomienia systemowe o kończących się produktach (raz dziennie, przy otwarciu aplikacji),
- **liczy wydatki**: paragon (ze skanu lub dodany ręcznie) zapisuje się w historii, a ekran „Wydatki” pokazuje sumę z miesiąca, 7 dni i całości, wykres 6 miesięcy oraz podział na kategorie (dane tylko na telefonie),
- zna 60 przepisów, zamienniki składników i skrócone terminy dla otwartych opakowań.

### Prywatność

- Dane (lodówka, lista zakupów) są tylko w `localStorage` przeglądarki. Brak konta i serwera.
- Obraz z aparatu nie jest nigdzie wysyłany.
- **Open Food Facts** jest domyślnie **wyłączone**. Po włączeniu (Więcej → Prywatność) aplikacja wysyła do `world.openfoodfacts.org` wyłącznie numer zeskanowanego kodu (serwer widzi też adres IP). Dane OFF: licencja ODbL, tworzone przez użytkowników.
- Zdjęcie lodówki i paragonu nadal jest **symulowane** (wyniki przykładowe).
- Przypomnienia o stałej porze przy zamkniętej aplikacji wymagałyby serwera push – ich nie ma.

### GitHub Pages

Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Adres: `https://czapamax.github.io/lodo-wka/`.

## Bezpieczeństwo alergii i diety

- Odpowiedzi z ankiety (dieta, alergie, nielubiane) działają w całej aplikacji: przepisy, ulubione, planer, lista zakupów, zamienniki i lodówka.
- Alergeny przepisu są **wyliczane ze składników** (katalog w `index.html`, obiekt `INGR`), a nie wpisywane ręcznie. Ręczne tagi są tylko dodatkiem.
- Przetworzone produkty i przyprawy oznaczane są jako „może zawierać" (np. szynka, mieszanki przypraw).
- Nierozpoznany składnik przy ustawionej alergii lub diecie wegetariańskiej blokuje przepis (zasada „lepiej zablokować niż przepuścić").
- Aplikacja nie daje gwarancji. Zawsze trzeba czytać skład na opakowaniu. Ustawienia są jedne na cały dom.

## Szczegółowe przepisy

`data/recipes-detail.js` zawiera rozbudowane kroki, wskazówki i zasady bezpieczeństwa żywności. `index.html` przyjmuje z niego tylko pola opisowe (`prep, cook, steps, tip, store, safety, intro, verified`), więc plik nie może zmienić składników ani alergenów. Wszystkie 60 przepisów to **przepisy robocze** (`verified:false`), niesprawdzone przez dietetyka lub kucharza.

## Profile domowników i zgoda (v7)

- Każdy domownik ma własną dietę, alergie i nielubiane produkty (Więcej → Domownicy → „Dieta i alergie”). Nieustawiony profil używa ustawień z ankiety, więc nikt nie zostaje bez filtra.
- Na ekranie Przepisy wybierasz, dla kogo gotujesz. Przepis niezgodny z którąkolwiek wybraną osobą jest ukrywany, a ostrzeżenie podaje imię osoby.
- Przy pierwszym uruchomieniu (i po zmianie `CONSENT_V`) trzeba zaakceptować zastrzeżenia. Data i wersja zgody są zapisane lokalnie. Pełny tekst jest w Więcej → Zastrzeżenia i zgoda (stała `TERMS` w `index.html`).
- Teksty zastrzeżeń są wersją roboczą i **przed publiczną premierą powinien je sprawdzić prawnik** (regulamin, polityka prywatności, dane o zdrowiu).

## Dowolny produkt i zgodność z przepisami (v8)

- Katalog składników (`INGR`) obejmuje ponad 200 pozycji i rodzajów (mięsa, ryby, owoce morza, nabiał, warzywa, owoce, makarony, ryże, kasze, sosy). Nazwy takie jak „stek wołowy” czy „łosoś atlantycki” są sprowadzane do składnika, którego używa przepis (funkcja `canon`).
- Produkt, którego nie ma w katalogu, można dodać zawsze. W lodówce pojawia się wtedy baner „Dotknij, aby uzupełnić”: wybierasz rodzaj, kategorię, alergeny albo „nie znam składu” i opcjonalnie składnik, który produkt zastępuje w przepisach. Zapis trafia do `S.custom` i działa od razu.
- Produkt bez opisu przy ustawionych alergiach jest oznaczony jako „nieznany skład”. Opcja „nie znam składu” traktuje go jak potencjalny alergen.
- Jeśli produkt z lodówki (np. mleko owsiane zamiast mleka) wnosi alergen, którego nie ma w przepisie, na ekranie przepisu pojawia się ostrzeżenie.
- Dodano 10 przepisów z wołowiną, schabem, indykiem, dorszem, krewetkami, tofu, fasolą, dynią i mięsem mielonym (r61–r70).

## Lista 300 produktów (v9)

`data/products.js` zawiera 300 typowych produktów. Każdy ma kategorię aplikacji, składnik, który widzą przepisy, alergeny, „może zawierać”, rodzaj (mięso, ryba, nabiał…), typowy termin ważności oraz domyślną jednostkę i ilość. W oknie „Dodaj produkt” przycisk „Wybierz z listy produktów” pokazuje je według kategorii z wyszukiwarką, a wpisywanie nazwy podpowiada tę samą listę. Aby dodać kolejny produkt, dopisz wiersz w tym pliku.

## Lista zakupów z katalogiem (v10)

Lista zakupów korzysta z tego samego katalogu produktów co lodówka: podpowiedzi nazw, przycisk „Z listy produktów” (można dodać kilka naraz), ilość i jednostka (podpowiadane z katalogu), grupowanie według kategorii oraz ostrzeżenia o alergenach i nieznanym składzie.

## 12 przepisów śniadaniowych (v11)

Dodano przepisy r71–r82 (jajecznica z boczkiem, omlet, wrap, jajka po turecku, twarożek, tosty z ciabatty, tofucznica, placuszki twarogowe, nocna owsianka, tosty francuskie, kasza jaglana z mango, bowl ze skyrem). Wszystkie składniki pochodzą z katalogu 300 produktów, przepisy mają szczegółowe kroki, a alergeny i dietę aplikacja liczy ze składników. Na ekranie Przepisy jest filtr „Śniadania”. Przepisy robocze, niezweryfikowane przez dietetyka.

## 12 przepisów obiadowych (v12)

Dodano przepisy r83–r94 (carbonara, bolognese, gnocchi z indykiem, udka z kurczaka, stir-fry, klopsiki z indyka, łosoś teriyaki, pstrąg, polędwiczka, gulasz wołowy, chili sin carne, bowl z tofu). Na 2 porcje, ze szczegółowymi krokami. Na ekranie Przepisy jest filtr „Obiady”. Poprawiono dopasowanie nazw: gnocchi, dymka, fasolka szparagowa, łosoś (w odmianie „łososia”), komosa ryżowa, ocet jabłkowy, makaron ryżowy. Przepisy robocze, niezweryfikowane przez dietetyka.

## 12 przepisów kolacyjnych (v13)

Dodano przepisy r95–r106 (caprese, grzanki z hummusem, pasta jajeczna, sałatka z kuskusem, serek wiejski, śledzie, quesadilla, zapiekanka z bagietki, pita z tofu, frittata, krem z dyni, krem pomidorowy z soczewicą) i filtr „Kolacje”. Poprawiono dopasowanie: skyr i serek wiejski są osobno, ocet balsamiczny osobno od jabłkowego, mleczko kokosowe nie jest już liczone jako nabiał, dodano pieczywo chrupkie. Przepisy robocze, niezweryfikowane przez dietetyka.

## Tło ze zdjęciem (v14)

Zdjęcie `img/tlo.jpg` jest tłem aplikacji. Tło jest widoczne tylko na ekranie Start.

## Nowy wygląd (v16)

Przeprojektowana warstwa wizualna: ciepłe kremowe tło, głęboka zieleń i stonowane złoto Premium, nagłówki w czcionce Fraunces, tekst w Inter (czcionki są w folderze `fonts/`, bez zewnętrznych zapytań, licencja SIL OFL), nowe karty, chipy, przyciski, półprzezroczysty pasek dolny, banery i ekran powitalny. Ekran Start ma powitanie zależne od pory dnia i znak aplikacji w nagłówku.

## v17 – 36 nowych przepisów (r107–r142)
- 12 śniadań, 12 obiadów i 12 kolacji (wiralowe hity, kuchnia azjatycka, fit). Wszystkie składniki rozpoznawane przez katalog 300 produktów; przepisy sprawdzone testem „pełna lodówka” (brak brakujących składników).
- Dodano dopasowania: wiśnie, ananas, bataty. Alergeny i dieta wyliczane z listy składników (nie ręcznie).

## v18 – 500 produktów w katalogu
- Dodano 200 produktów (301–500): pieczywo specjalne, sery, mięsa i wędliny, ryby i owoce morza, makarony i kasze świata, warzywa, grzyby, owoce, strączki, orzechy, sosy, przyprawy, mąki, buliony i płyny. Każdy ma kategorię, alergeny, „może zawierać", rodzaj (mięso/ryba/nabiał), termin ważności i opakowanie.
- Produkty są dostępne przy dodawaniu do lodówki i na liście zakupów (z podziałem na kategorie i ostrzeżeniami o alergenach).
- Nowe produkty mają własne dopasowania (np. masło migdałowe ≠ masło), więc nie wpływają na działanie dotychczasowych przepisów.

## v19 – motyw dark luxury
- Tło głównego ekranu: antracyt #121212; akcenty (ikony, banery, pola, przyciski, aktywne zakładki): przygaszone złoto; tekst: ciepła biel.
- Zdjęcie na ekranie Start przyciemnione, żeby pasowało do ciemnego motywu. Kolory ostrzeżeń (alergie, termin ważności) pozostały czerwone i bursztynowe, żeby były czytelne.
- Czcionki bez zmian (Fraunces i Inter).

## v20 – wybór tła (czarne / białe)
- Więcej → Wygląd: przełącznik „Czarne / Białe". Domyślnie czarne (dark luxury), wybór zapamiętywany i zachowywany po resecie prototypu.
- Motyw biały: ciepła biel, przygaszone złote akcenty, ciemne banery z złotem.
- Ostrzeżenia alergenowe i terminów zachowują czerwone/bursztynowe kolory w obu motywach.

## v21 – tło na panelu Lodówka
- Zdjęcie wnętrza lodówki (`img/lodowka.jpg`) jako tło tylko na ekranie Lodówka; ściemnione w motywie czarnym, rozjaśnione w białym. Dodane do cache offline (sw.js v19).

## v22 – tła na panelach Przepisy i Więcej
- `img/przepisy.jpg` (blat z przyprawami) na ekranie Przepisy, `img/wiecej.jpg` (jasna tkanina ze złotem) na ekranie Więcej; wygaszane w motywie czarnym. Cache offline: sw.js v20.

## v23 – nielubiane produkty: cały katalog 500
- Ankieta („Czego nie lubisz?") i profil domownika: wyszukiwarka + wszystkie 500 produktów wg kategorii, licznik zaznaczonych, nadal własne wpisy.
- Dopasowanie do przepisów: po nazwie lub po tym samym składniku w przepisach (np. „Cebula czerwona" ukrywa przepisy z cebulą).

## v24 – spójność składników, gramatury, posiłki
- Każdy z 142 przepisów ma pole `meal` (śniadanie / obiad / kolacja); filtry w Przepisach obejmują całą bazę.
- Dopasowanie produktów do składników: koniec fałszywych par (sardynki ≠ pomidor, sałata masłowa ≠ masło, granat ≠ parmezan, sok jabłkowy ≠ jabłko, serek śmietankowy ≠ śmietana, olej sezamowy ≠ rzepakowy itd.). Rodziny rozdzielone wg realnych zamienników (np. orzechy każdy osobno, cięcia mięsa, bułki/chleb/bagietka, ryże specjalne). Realne zamienniki pokazywane są jako „zamiennik” (SUBS).
- 83 produkty z jednostką „opak” mają teraz gramaturę (g/ml/szt), więc przepis sprawdza ilość.
- Wskazówki bezpieczeństwa (`safety`) dopisane do 41 przepisów, które ich nie miały.

## v25 – poprawka graficzna
- Pola wyboru (jednostka, kategoria) w Lodówce i na Liście zakupów: naprawiony wzór ze złotych strzałek zamiast jednej strzałki (oba motywy).

## v26
- Nowy produkt: Pinsa (gotowa) w katalogu (Pieczywo, gluten, 45 dni, 1 szt.) – teraz 501 produktów.

## v27
- Usunięty wybór „Gotuję dla:” w Przepisach – zawsze liczą się wszyscy domownicy (bezpieczniej dla alergii). Liczbę porcji nadal ustawia się ręcznie.

## v28
- Usunięty wybór właściciela przy dodawaniu produktów (ręcznie i z kodu kreskowego) oraz przełącznik „Moje” w Lodówce – wszystkie produkty są wspólne.

## v29
- Domownicy: usunięte liczniki produktów na osobę, przycisk „To ja” i opisy o produktach „czyichś”; pokazuje się tylko licznik „Wspólne”. Dane demo i zapisane produkty są wspólne.
