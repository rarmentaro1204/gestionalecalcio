# gestionalecalcio

POC di un gestionale **commerciale** per società di calcio: sponsorizzazioni, vendita spazi pubblicitari, partnership, cambi merce e hospitality.

Apri `index.html` in un browser: nessuna installazione, nessun server. I dati demo sono generati rispetto alla data odierna e salvati nel `localStorage` del browser.

## Moduli
- **Home** – obiettivo stagione (denaro, cambio merce, pipeline probabile), 4 indicatori chiave e una lista unica "Da fare" (attività, rate da incassare, rinnovi, consegne) con azioni in un clic.
- **Pipeline** – board a colonne con drag & drop oppure vista lista; dal dettaglio si cambia fase con un clic e "Segna come vinta" crea il contratto.
- **Offerte** – generatore di proposte in 5 passi (Sponsor → Obiettivi → Proposte → Condizioni → Anteprima). Genera in automatico 3 alternative Gold/Silver/Bronze con gli spazi liberi adatti a obiettivi e budget; sconti di riga in cascata ("5+3") più sconto generale, quota in cambio merce, arrotondamento o prezzo fisso, piano pluriennale con aumento annuo. Documento A4 stampabile/PDF (copertina, lettera, perché il club, proposte, condizioni con firme). Registro con stato Bozza/Inviata/Accettata/Rifiutata: "inviata" sposta la trattativa in Proposta e crea il follow-up, "accettata" crea il contratto con rate e consegne.
- **Ricerca sponsor** – elenco di aziende da contattare con punteggio di affinità (settore, distanza, dimensione, segnali recenti), filtri, scheda con proposta consigliata e link per trovare il referente (LinkedIn, Google, sito). "Aggiungi" crea azienda, lead in pipeline e chiamata; "Prepara un'offerta" apre il generatore. Importazione di liste incollate da Excel.
- **Aziende** – clienti, prospect ed ex partner con scheda a schede (panoramica, contatti, opportunità, contratti).
- **Contatti** – rubrica con peso decisionale.
- **Contratti** – stato automatico, denaro + cambio merce, pagamenti e consegne da spuntare, avvio rinnovo.
- **Spazi** – listino con venduto / in trattativa / libero.
- **Attività** – inserimento rapido in una riga e lista per scadenza.
- **Impostazioni** – nome e colore del club, utente, obiettivo, backup e ripristino.
- Ricerca rapida ovunque con ⌘K / Ctrl+K o "/".

La ricerca di mercato sui CRM è in `RICERCA.md`.

Nomi di club, aziende e persone sono di fantasia.
