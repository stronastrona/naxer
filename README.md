# NAXER

Osobny projekt NAXER: samodzielny kalkulator (jeden plik `index.html`, bez zależności)
z animowanym tłem aurory, logo NAXER i formularzem „Wyślij zapytanie”.

## Stopy roczne

| Kwota        | Stopa  |
|--------------|--------|
| do 1000 zł   | 15%    |
| do 4000 zł   | 17%    |
| do 8000 zł   | 18,5%  |
| powyżej 8000 | 20%    |

Zysk = kwota × stopa, wypłata rozłożona na 12 miesięcy.

## Zapytania

Formularz zapisuje adres e-mail do tabeli `naxer_requests` w Supabase (zwykłe `fetch`
do REST API, klucz `anon` — dostęp kontrolują polityki RLS). Maile nie są jeszcze
wysyłane; zapytania obsługuje się ręcznie.

## Uruchomienie

Wystarczy otworzyć `index.html` w przeglądarce albo wrzucić folder na dowolny hosting
statyczny (np. GitHub Pages).
