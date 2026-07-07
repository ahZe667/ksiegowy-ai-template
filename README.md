# Moja księgowość — repo agentowe ksiegowy-ai

Prywatne repo księgowo-podatkowe dla JDG, prowadzone z agentem AI (Claude Code, Codex
lub inny czytający `AGENTS.md`). Struktura i narzędzia pochodzą z projektu
[ksiegowy-ai](https://github.com/ahZe667/ksiegowy-ai).

> **Uwaga**: to narzędzie nie jest poradą podatkową. Wyniki i rekomendacje weryfikuj
> ze stanem prawnym i w razie wątpliwości z doradcą podatkowym.

## Start

1. `uv sync` — instaluje pakiet `ksiegowy-ai` (parsery, kalkulatory, skaner).
2. Uzupełnij `profil/` własnymi faktami podatkowymi (forma opodatkowania, VAT, ZUS).
3. Dokumenty wrzucaj do `inbox/`; archiwum trzymaj w `dokumenty/` (obie poza gitem).
4. Sekrety (tokeny KSeF, dane e-Deklaracji) trzymaj poza repo,
   np. w `~/.config/advisor/*.json`.
5. Uruchom agenta — instrukcja systemowa jest w `AGENTS.md`.

## Higiena danych

Przed każdym commitem: `uv run ksiegowy-ai skan-wrazliwe .` — wykrywa NIP/PESEL/numery
rachunków i prywatne frazy (plik frazy trzymaj poza gitem, wskaż go opcją `--frazy`).
To repo trzymaj prywatnie; katalogi z danymi są domyślnie w `.gitignore`.

## Struktura

- `AGENTS.md` — instrukcja dla agenta.
- `STAN.md` — bieżące sprawy, terminy i braki.
- `TODO.md` — backlog roboczy systemu.
- `profil/` — fakty o podatniku i firmie.
- `wiedza/` — notatki o obowiązkach, kosztach, VAT/KSeF, IP Box.
- `inbox/`, `dokumenty/`, `ewidencja/`, `raporty/` — dane lokalne, poza gitem.
