# Kalendarz obowiązków JDG

> Stan na 2026-07-10 — przed użyciem zweryfikuj w aktualnych źródłach
> (podatki.gov.pl, biznes.gov.pl, zus.pl). Terminy wyliczaj poleceniem
> `ksiegowy-ai terminy` (uwzględnia przesunięcia za weekendy i święta).

## Cykl miesięczny (obowiązki za miesiąc poprzedni)

| Dzień bazowy | Obowiązek | Podstawa |
|---|---|---|
| 15. | wystawienie faktury sprzedażowej za poprzedni miesiąc (KSeF) | art. 106i ust. 1 ustawy o VAT |
| 20. | zaliczka PIT / ryczałt na mikrorachunek | art. 44 ust. 6 ustawy o PIT; art. 21 ust. 1a ustawy o ryczałcie |
| 20. | ZUS: e-DRA + składki (JDG bez pracowników) | art. 47 ust. 1 pkt 1 ustawy o sus |
| 25. | JPK_V7M + wpłata VAT (podatnik VAT czynny) | art. 99 ust. 1, art. 103 ust. 1 ustawy o VAT |

Termin przypadający na sobotę lub dzień ustawowo wolny przesuwa się na
pierwszy dzień roboczy po nim (art. 12 § 5 Ordynacji podatkowej).
Od 2025 Wigilia (24.12) jest dniem ustawowo wolnym.

## Cykl roczny

| Termin bazowy | Obowiązek |
|---|---|
| 20.02 | okno zmiany formy opodatkowania (do 20. dnia miesiąca po pierwszym przychodzie) |
| 30.04 | zeznanie roczne: PIT-36L (liniowy) / PIT-36 (skala) / PIT-28 (ryczałt); PIT-38 przy kapitałach |
| 20.05 | roczne rozliczenie składki zdrowotnej w DRA za kwiecień |

## Progi i limity do monitorowania

- limit zwolnienia podmiotowego VAT (2026: 240 000 zł — art. 113 ust. 1),
- próg skali 120 000 zł (drugi próg 32%),
- progi zdrowotnej ryczałtowców: 60 000 / 300 000 zł przychodu rocznie,
- limit jednorazowej amortyzacji niskocennych środków trwałych: 10 000 zł.

Wartości liczbowe pochodzą z rejestru `stawki.py` pakietu ksiegowy-ai —
tam są źródła i daty weryfikacji każdej kwoty.

## Źródła

- ustawa o PIT, ustawa o VAT, ustawa o sus, Ordynacja podatkowa
- https://www.podatki.gov.pl • https://www.biznes.gov.pl • https://www.zus.pl
