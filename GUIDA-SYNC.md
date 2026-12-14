# Lavorare su più PC senza perdere progressi

L'idea è semplice: **GitHub è l'unica fonte di verità**. Ogni PC scarica
l'ultima versione all'inizio e la ricarica alla fine.

## 1. Preparazione (una volta sola per ogni PC)

1. Installa Git: https://git-scm.com/downloads
2. Configura nome ed email (gli stessi su tutti i PC):
   ```
   git config --global user.name "Il tuo nome"
   git config --global user.email "la-tua-email"
   ```
3. Accedi a GitHub. Il modo più semplice è GitHub CLI (https://cli.github.com):
   ```
   gh auth login
   ```
4. Scarica il repository in una cartella a tua scelta:
   ```
   git clone https://github.com/Negus72/Guida-Claude.git
   cd Guida-Claude
   ```

## 2. Ogni volta che inizi a lavorare

```
git pull
```
Così hai le modifiche fatte sull'altro PC. Poi apri Claude nella cartella
del repository: leggerà `CLAUDE.md` e saprà a che punto sei.

## 3. Ogni volta che finisci (anche se fai solo una pausa lunga)

1. Chiedi a Claude di aggiornare la sezione "Stato attuale" di `CLAUDE.md`.
2. Salva e invia:
   ```
   git add -A
   git commit -m "Descrivi cosa hai fatto"
   git push
   ```

Regola d'oro: **pull all'inizio, push alla fine**. Se lo fai sempre,
non perderai mai nulla.

## 4. Se qualcosa va storto

- **`git push` rifiutato** ("rejected", "fetch first"): sull'altro PC c'è
  qualcosa di nuovo. Esegui `git pull`, poi di nuovo `git push`.
- **Conflitto** ("CONFLICT" dopo un pull): lo stesso file è stato modificato
  su due PC. Chiedi a Claude: "risolvi il conflitto di git" e poi fai
  commit e push.
- **Hai dimenticato il push sull'altro PC**: non c'è modo di recuperarlo da
  qui. Torna su quel PC, fai commit e push, poi `git pull` su questo.

## 5. Claude sul web (claude.ai/code)

Se usi Claude dal browser, collega il repository al progetto: Claude
lavorerà direttamente su GitHub e proporrà le modifiche come pull request.
Dopo averle unite (merge), fai `git pull` sui PC per averle in locale.
