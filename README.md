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
