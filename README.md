# CV Generator — Pacchetto pronto all'uso

Contenuto del pacchetto:
- `index.html` — Web app (client-side) che genera PDF (CV + lettera).
- `templates_premium.zip` — (incluso nello ZIP principale) contiene 3 template premium HTML.
- `README.md` — questo file.
- `MARKETING.md` — testi pronti per Fiverr, LinkedIn, Facebook.
- `GIG_DESCRIPTIONS.txt` — descrizioni pronte per Fiverr.

## Obiettivo
Pubblicare la pagina gratis su GitHub Pages e vendere i template premium tramite Gumroad o PayPal. Tutto funziona **senza server**: il PDF è generato nel browser dell'utente.

---

## PASSI RAPIDI (copia/incolla) — Pubblicazione su GitHub Pages

Opzione A — usare Git (raccomandato se sai usare git):

1. Apri terminale nella cartella del progetto (dove hai estratto i file).
2. Esegui:
```bash
git init
git checkout -b main
git add .
git commit -m "Initial commit - CV generator"
# sostituisci USERNAME e REPO con i tuoi
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. Vai sul repository su GitHub → Settings → Pages → scegli "Deploy from a branch" → Branch: `main`, Folder: `/ (root)` → Save. La tua pagina sarà pubblicata (leggi anche Quickstart GitHub Pages). (Vedi nota: guida GitHub Pages). citeturn0search11

Opzione B — senza git:
1. Crea un repository nuovo su GitHub.
2. Vai su "Add file" → "Upload files" e trascina TUTTI i file della cartella.
3. Commit e poi segui Settings → Pages come sopra.

---

## IMPOSTARE PAGAMENTI (Gumroad consigliato)

**Gumroad (consigliato)**:
1. Crea un account su Gumroad.
2. Products → New Product → Digital product → Carica `templates_premium.zip` (o i file HTML).
3. Imposta prezzo (es. €5) e pubblica. Copia l'URL del prodotto e incollalo in `index.html` al posto di `REPLACE_WITH_PAYMENT_LINK`. Vedi la doc Gumroad per i dettagli. citeturn0search12

**PayPal (alternativa)**:
1. Vai su https://www.paypal.com/buttons e crea un "Buy Now" o "Pay" link.
2. Copia il link generato e incollalo in `index.html` al posto di `REPLACE_WITH_PAYMENT_LINK`. Documentazione PayPal: come creare link/bottone. citeturn0search6turn0search1

Esempio per sostituire il link (da terminale, macOS/Linux):
```bash
# sostituisci con il tuo link gumroad
LINK="https://gum.co/il-tuo-prodotto"
sed -i "s|REPLACE_WITH_PAYMENT_LINK|$LINK|g" index.html
```
Se sei su Windows usa un editor di testo (Notepad++) e cerca `REPLACE_WITH_PAYMENT_LINK`.

---

## COME CONSEGNARE ORDINI MANUALI (Fiverr / richieste dirette)
- Il cliente paga (es. su Fiverr). Apri `index.html` localmente, compila i campi, premi "Genera PDF" e invia il PDF al cliente.
- Se il cliente acquista tramite Gumroad, Gumroad consegna automaticamente `templates_premium.zip`.

---

## TECNICAL NOTES
- Il PDF viene generato usando `html2canvas` + `jsPDF` nel browser (nessun server). Se vuoi migliorare resa e multi-pagina, puoi integrare `html2pdf.js` o regolare scale. Per esempi e guide su come generare PDF client-side vedi le risorse jsPDF/html2canvas. citeturn0search21turn0search13

---

## FILE INCLUSI NELLO ZIP `templates_premium.zip`
- `premium_modern.html`
- `premium_elegant.html`
- `premium_creative.html`

---

## NOTE LEGALI E SUGGERIMENTI
- Non includere informazioni sensibili nella repo pubblica.
- Metti un prezzo di lancio basso (es. €5) per ottenere le prime vendite rapidamente.
- Dopo 5-10 vendite, crea pacchetti (CV + revisione) per aumentare il ricavo.
