# WIZJO – generator wniosków

Aplikacja dla zespołu PCR Butterfly do przygotowywania wniosków o dofinansowanie (NGO i partnerstwa). Wersja robocza 0.1.

## Co robi

1. **Dane wyjściowe** – wnioskodawca, partner, program, problem, pomysł, potrzeby, grupa docelowa, okres, wartość.
2. **Profile instytucji** – asystent wyszukuje publiczne informacje o wnioskodawcy i partnerze i opisuje ich potencjał (ze źródłami).
3. **Analiza eksperta** – dopasowanie do programu, priorytetu i działania, terminy naborów, zasadność partnerstwa, kryteria premiujące, ryzyka.
4. **Treść wniosku** – 11 pól z licznikiem znaków na żywo (ze spacjami, bez spacji, słowa) i limitem ustawianym dla każdego pola; przyciski „Napisz to pole”, „Dopasuj do limitu”, „Wzmocnij merytorycznie”.
5. **Budżet** – pozycje w podziale na zadania, koszty pośrednie, wkład własny, propozycja asystenta.
6. **Word** – eksport całości do pliku .docx.
8. **Zleć asystentowi** – polecenia zwykłym językiem (np. „znajdź mi na ten miesiąc projekt dla PERSADY”); asystent sam wyszukuje nabory, zakłada wniosek i otwiera zakładki; po uruchomieniu podpowiada, co w ciągu 30 dni zacząć pisać.
7. **Kalendarz naborów** – asystent wyszukuje nabory (UE, krajowe, regionalne), wpisuje start, koniec i datę „zacznij pisać”; sprawdzanie raz w tygodniu po uruchomieniu; eksport do Google/Outlook (.ics).

## Jak działa technicznie

- Jedna strona (HTML + CSS + JS), bez serwera, publikowana przez GitHub Pages; instaluje się jak aplikacja (PWA).
- Wnioski i ustawienia zapisują się tylko w przeglądarce użytkownika (localStorage); kopia zapasowa jako plik .json.
- Asystent: modele Claude przez API Anthropic, wywoływane bezpośrednio z przeglądarki. Każda osoba wpisuje klucz API w Ustawieniach; klucz zostaje na jej urządzeniu.
- Dostęp: klucz w formacie `WZ-XXXXX-XXXXX-XXXX`, sprawdzany lokalnie (suma kontrolna SHA-256). Klucze generuje administratorka poza repozytorium.

## Pliki

- `index.html` – aplikacja
- `jszip.min.js` – biblioteka do budowy pliku .docx (JSZip 3.10.1, licencja MIT)
- `manifest.webmanifest`, `service-worker.js`, `ikona-*.png` – instalacja i praca offline

## Baza wiedzy eksperta 2027
Plik `wiedza-2027.md` zawiera bazę wiedzy o pisaniu wniosków na 2027 r. (stan na 17.12.2026). Ta sama treść jest wbudowana w `index.html` (stała `WIEDZA`) i trafia do asystenta jako instrukcja systemowa przy każdym zapytaniu. Przy aktualizacji zmieniaj oba miejsca.
