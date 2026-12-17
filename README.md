# Madia

Scheda tecnica per impasti di pizza: dosi in grammi con le percentuali del panettiere, lievito (formula della Confraternita della Pizza), piano dei tempi con gli orari, strumenti per quando cambi i piani (Devo uscire, Margini), miscela farine e archivio delle schede con l'esito.

## Pubblicare su GitHub Pages

1. Crea un repository (per esempio `madia`) e carica **tutti** i file di questa cartella, compresa `icons/`.
2. Nel repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, cartella `/ (root)`, poi **Save**.
3. Dopo un minuto l'app è su `https://<tuo-utente>.github.io/madia/`.

## Installare sul telefono

- **Android (Chrome):** apri l'indirizzo, menu ⋮ → **Installa app** (o «Aggiungi a schermata Home»).
- **iPhone (Safari):** apri l'indirizzo, tasto Condividi → **Aggiungi alla schermata Home**.

Una volta aperta, funziona anche senza rete.

## Portare i dati dall'app in Claude

Ogni indirizzo tiene i suoi dati. Per spostarli:
1. Nell'app in Claude: ⚙ Impostazioni → **F — Backup** → **Copia il backup**.
2. Nell'app installata: ⚙ Impostazioni → **F — Backup**, incolla e **Carica il backup**.

## Aggiornare

Sostituisci `index.html` e cambia `VERSION` in `sw.js` (per esempio `madia-1.0.1`), così il telefono scarica la versione nuova.
