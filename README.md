# Urodziny z planem

Zaproszenie na urodziny, na którym gość z góry wybiera temat i czas rozmowy. Jeden plik `index.html`, bez bibliotek.

Projekt z odcinka 2 serii „Nie rób tego sam” na kanale Pomysłowy Promptomir. Kod napisał Claude Code.

**Zobacz, jak działa:** https://urodziny-z-planem.vercel.app

## Jak uruchomić

1. Pobierz projekt: zielony przycisk **Code**, potem **Download ZIP**. Rozpakuj.
2. Otwórz plik `index.html` w przeglądarce. Nic nie trzeba instalować.

## Co podmienić na swoje

- **Adres e-mail:** w pliku `index.html` znajdź linię `const EMAIL = "ja@example.com";` i wpisz swój. Po opublikowaniu strony każdy zobaczy ten adres, więc nie podawaj prywatnego.
- **Termin i miejsce:** „Sobota”, „18:00” i „Mój dom”. Termin jest też w treści maila (`const tresc`).
- **Tematy rozmów:** trzy linie z `name="temat"`.

Możesz też poprosić o to Claude'a: „Zmień adres na … i datę na …”.

## Jak działa mail

Po kliknięciu „Potwierdzam” otwiera się program pocztowy gościa z gotową wiadomością. Gość sam naciska „Wyślij”. Strona nie ma serwera, haseł ani kluczy i niczego nie zapisuje.

## Jak wrzucić do internetu

1. Zrób kopię tego projektu na swoim koncie: przycisk **Fork**.
2. Na [vercel.com/new](https://vercel.com/new) wybierz swoją kopię i kliknij **Deploy**. Ustawień nie zmieniaj.

## Polecenia z filmu

```
Zrób stronę z zaproszeniem na moje urodziny w stylu wiktoriańskiej Anglii. Jeden plik index.html, bez dodatkowych bibliotek. Sobota, godzina 18, u mnie w domu. Gość wpisuje imię i wybiera jeden z trzech tematów rozmowy: polityka, pogoda, remont. Po kliknięciu "Potwierdzam" ma wysłać do mnie maila z danymi w formularzu, na adres ja@example.com. Stronę przetestuję sam.
```

```
Dodaj listę "Czas rozmowy" z opcjami 5, 10 i 15 minut. Dopisz wybrany czas do gotowej wiadomości. Zmień plik zwykłą edycją, bez skryptów. Przetestuję sam.
```
