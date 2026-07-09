# Formy opodatkowania JDG

> Stan na 2026-07-10 — przed decyzją zweryfikuj stawki i limity w aktualnych
> źródłach (podatki.gov.pl). Wyliczenia rób kalkulatorem
> (`ksiegowy-ai zaliczka-pit`), nie „na oko".

## Porównanie (2026)

| | Liniowy | Skala | Ryczałt |
|---|---|---|---|
| stawka PIT | 19% | 12% / 32% (próg 120 000) | wg PKWiU (IT zwykle 12%; usługi 8,5%) |
| kwota wolna | brak | 30 000 zł (kwota zmniejszająca 3 600) | brak |
| koszty uzyskania | tak | tak | **nie** |
| zdrowotna | 4,9% dochodu (min. 432,54) | 9% dochodu (min. 432,54) | ryczałtowo wg progu: 498,35 / 830,58 / 1 495,04 |
| zdrowotna w PIT | odliczenie do limitu rocznego (2026: 14 100) | brak | 50% zapłaconych składek od przychodu |
| wspólne rozliczenie z małżonkiem / ulgi | nie | tak | nie (większość ulg niedostępna) |
| IP Box (5%) | tak | tak | nie |

## Reguły kciuka

- Wysokie koszty albo IP Box → liniowy lub skala.
- Niskie koszty i stawka 12% (IT) → ryczałt bywa najtańszy, ale odcina
  koszty, ulgi i IP Box — policz na własnych liczbach.
- Skala wygrywa przy dochodzie ~do progu (kwota wolna + ulgi + wspólne
  rozliczenie), liniowy przy wysokich dochodach bez prawa do ulg.

## Zmiana formy

Oświadczenie do 20. dnia miesiąca następującego po miesiącu pierwszego
przychodu w roku (zwykle 20 lutego) — przez CEIDG. Decyzję podejmuj na
danych z poprzedniego roku (symulacja trzech form na własnej ewidencji).

Podstawa: art. 9a ust. 2 i art. 30c ustawy o PIT; art. 9 ust. 1 i art. 12
ustawy o ryczałcie; art. 79a ustawy o świadczeniach opieki zdrowotnej.

## Źródła

- https://www.podatki.gov.pl/pit/ • https://www.biznes.gov.pl
- rejestr stawek pakietu (`stawki.py`) — kwoty ze źródłami i datami weryfikacji
