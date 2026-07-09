# VAT i KSeF

> Stan na 2026-07-10 — harmonogram KSeF i limity weryfikuj na
> podatki.gov.pl/ksef przed podjęciem decyzji; przepisy przejściowe
> zmieniały się kilkukrotnie.

## VAT czynny czy zwolnienie podmiotowe

- Limit zwolnienia podmiotowego: **240 000 zł** od 01.01.2026 (art. 113
  ust. 1 ustawy o VAT; do końca 2025 było 200 000 zł).
- VAT czynny opłaca się przy klientach B2B (odliczasz naliczony);
  zwolnienie upraszcza życie przy klientach indywidualnych.
- JPK_V7M co miesiąc do 25. (możliwy kwartalny JPK_V7K po 12 miesiącach
  statusu czynnego, art. 99 ust. 3).

## KSeF (Krajowy System e-Faktur)

- Obowiązek wystawiania faktur w KSeF: od **01.02.2026** podatnicy więksi
  (sprzedaż 2024 > 200 mln zł), od **01.04.2026** pozostali; wg stanu na
  2026-07 przewidziano okresy przejściowe (m.in. faktury z kas i offline)
  — sprawdź aktualny harmonogram.
- Faktura sprzedażowa: wystaw do 15. dnia miesiąca po miesiącu sprzedaży
  (art. 106i ust. 1). Numer KSeF = dowód wprowadzenia.
- Faktury kosztowe pobieraj z KSeF (pakiet: `ksiegowy_ai.ksef` do XML,
  `ksiegowy_ai.ksef_api` do API — tylko odczyt bez wyraźnej zgody).

## Import usług (subskrypcje zagraniczne: AI, SaaS)

Usługi od podatników z UE/spoza UE (art. 28b): VAT rozlicza nabywca —
należny = naliczony w tym samym JPK (neutralne przy pełnym prawie do
odliczenia), przeliczenie po kursie NBP z dnia poprzedzającego
(`ksiegowy_ai.nbp.kurs_d_minus_1`). Wymaga rejestracji **VAT-UE**
(także przy WNT — zakupach towarów z UE).

## Płatności

VAT na mikrorachunek podatkowy do 25. dnia miesiąca za miesiąc poprzedni;
zaokrąglenie do pełnych złotych (art. 63 § 1 Ordynacji).

## Źródła

- https://www.podatki.gov.pl/ksef/ • https://www.podatki.gov.pl/vat/
- ustawa o VAT (art. 28b, 99, 103, 106i, 113, 146ef)
