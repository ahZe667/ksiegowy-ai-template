# ZUS przedsiębiorcy (JDG bez pracowników)

> Stan na 2026-07-10 — kwoty zmieniają się co roku (płaca minimalna,
> prognozowane przeciętne wynagrodzenie). Zweryfikuj na zus.pl przed użyciem;
> aktualne kwoty liczy `ksiegowy_ai.kalkulatory.skladki_spoleczne`.

## Etapy ulg (w kolejności)

1. **Ulga na start** — 6 miesięcy bez składek społecznych (art. 18 ust. 1
   Prawa przedsiębiorców); zdrowotna należna od pierwszego miesiąca.
2. **Preferencyjne składki** — 24 miesiące od podstawy 30% płacy minimalnej
   (art. 18a ustawy o sus); 2026: podstawa 1 441,80 zł → 420,86 zł/mc
   bez chorobowego, 456,18 zł z chorobowym. Bez FP/FS.
3. **Mały ZUS Plus** (opcjonalnie, przy przychodzie ≤ 120 000 zł rocznie) —
   podstawa od dochodu; maks. 36 miesięcy w ciągu 60 (art. 18c ustawy o sus).
4. **Pełny ZUS** — podstawa 60% prognozowanego przeciętnego wynagrodzenia
   (art. 18 ust. 8); 2026: 5 652,00 zł → ok. 1 788,29 zł/mc bez chorobowego
   (z FP/FS), 1 926,76 zł z chorobowym.

## Procenty składek

emerytalne 19,52% • rentowe 8% • chorobowe 2,45% (dobrowolne!) •
wypadkowe 1,67% (płatnicy do 9 ubezpieczonych) • FP+FS 2,45%
(nienależne, gdy podstawa niższa od płacy minimalnej — czyli na preferencji).

## Zdrowotna (niezależna od etapu ulg społecznych)

- skala: 9% dochodu; liniowy: 4,9% dochodu — obie nie mniej niż minimalna
  (9% płacy minimalnej; rok składkowy od lutego do stycznia),
- ryczałt: stała kwota wg progu przychodu (60/300 tys.).

## Praktyka

- e-DRA i składki do 20. dnia miesiąca za miesiąc poprzedni.
- Chorobowe: dobrowolne; bez niego brak zasiłków (świadoma decyzja).
- **Wakacje składkowe**: raz w roku zwolnienie ze składek społecznych za
  1 miesiąc (wniosek RWS w miesiącu poprzedzającym; zdrowotna pozostaje) —
  art. 17a ustawy o sus (od 11.2024).
- Pilnuj przerejestrowań między etapami (ZUS ZWUA/ZUA z właściwym kodem).

## Źródła

- https://www.zus.pl (kwoty i poradniki) • ustawa o systemie ubezpieczeń społecznych
- rejestr stawek pakietu (`stawki.py`)
