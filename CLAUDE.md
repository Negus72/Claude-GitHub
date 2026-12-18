# CLAUDE.md

Questo file viene letto da Claude all'inizio di ogni sessione, su qualsiasi PC.
Tienilo aggiornato: è la "memoria condivisa" del progetto.

## Obiettivo del progetto
<!-- Descrivi in 2-3 righe cosa stai costruendo e perché. -->
- ...

## Regole per Claude
- Rispondi sempre in italiano.
- Ragiona passo passo e spiega cosa stai facendo.
- Pull, commit e push sono automatici (hook in `.claude/settings.json`). Se all'avvio
  ricevi un avviso di CONFLITTO o di sync non riuscita, segnalalo subito all'utente
  e aiutalo a risolverlo prima di fare altro.
- A fine lavoro: aggiorna la sezione "Stato attuale" qui sotto (comando `/stato`).
- Non usare mai `git push --force`.

## Convenzioni
- Messaggi di commit brevi e in italiano, al presente (es. "Aggiunge pagina contatti").
- Un commit per ogni passo logico concluso.
<!-- Aggiungi qui stile di codice, cartelle, strumenti usati, ecc. -->

## Struttura del repository
- `CLAUDE.md` — questo file (obiettivi, regole, stato).
- `GUIDA-SYNC.md` — come lavorare su più PC senza perdere progressi.
- `.claude/settings.json` e `.claude/hooks/` — sincronizzazione automatica con GitHub.
- `.claude/commands/` — comandi `/stato` (aggiorna lo Stato attuale e lo invia) e `/sync` (sincronizza subito).
- `README.md` — presentazione breve.

## Stato attuale
<!-- Aggiornalo a fine di ogni sessione. -->
- **Ultimo aggiornamento:** 2026-12-14
- **Fatto:** creato il repository con CLAUDE.md e guida alla sincronizzazione.
- **In corso:** —
- **Prossimi passi:** compilare la sezione "Obiettivo del progetto".
