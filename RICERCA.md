# CRM commerciali per società di calcio — analisi di mercato

Ambito: gestione **lato commerciale** di un club (vendita spazi pubblicitari, sponsorizzazioni, partnership/collaborazioni, cambi merce / value-in-kind, hospitality), non la parte sportiva o di tesseramento.

## 1. Le famiglie di software

| Famiglia | Prodotti di riferimento | Per chi | Punti di forza | Limiti |
|---|---|---|---|---|
| **Piattaforme verticali di sponsorship** | KORE Software (Two Circles, acquisita ott. 2024), SponsorCX, wehave, SportsRM | Club professionistici, leghe, venue | Inventario asset, assemblaggio deal, ciclo di vita del contratto, fulfillment e proof-of-performance, ROI per lo sponsor | Costi enterprise, prezzi su richiesta, spesso in inglese e pensati per mercato USA/UK |
| **Data / market intelligence** | SponsorUnited, Relo Metrics, MVP Index | Uffici partnership strutturati | Banche dati di chi sponsorizza cosa, valutazione media dell'esposizione | Non sostituiscono il CRM operativo |
| **CRM generalisti adattati** | Salesforce (Inter, SSC Napoli con Var Group), Microsoft Dynamics, HubSpot, Zoho, Pipedrive (es. Lech Poznań), monday.com | Club di ogni dimensione | Pipeline, anagrafiche, automazioni, integrazioni, ecosistema | Inventario asset, fulfillment e cambi merce vanno costruiti su misura |
| **Gestionali per società sportive (IT)** | Golee, TeamSystem (CRM / Sport) | Dilettanti e settori giovanili | Tesseramento, quote, segreteria; qualche strumento per sponsor | Modulo commerciale leggero: niente inventario né fulfillment strutturato |

## 2. Funzionalità ricorrenti nei prodotti verticali

1. **Anagrafica aziende e contatti** con ruolo decisionale (decisore, influencer, operativo) e storico interazioni.
2. **Pipeline opportunità** per fasi (lead → qualificato → proposta → negoziazione → chiuso), probabilità e valore ponderato, previsione di chiusura.
3. **Inventario asset** (rate card): maglia, LED bordocampo, cartellonistica, backdrop, hospitality, digital/social, naming rights, matchday. Stato *disponibile / opzionato / venduto* per evitare doppie vendite.
4. **Proposte e deal builder**: pacchetti composti da asset con listino e sconti.
5. **Contratti**: durata, valore cash e **value-in-kind** (cambio merce/servizi), piano rate, fatturazione, rinnovi e scadenze, opzioni di prelazione.
6. **Fulfillment / deliverables**: checklist di cosa il club deve erogare (uscite LED, post, eventi, biglietti), con prova di erogazione (foto/video) da mostrare allo sponsor.
7. **Monitoraggio incassi** rata per rata, scaduti e solleciti.
8. **Rinnovi**: allarmi a 90/60/30 giorni, stato della trattativa di rinnovo.
9. **Dashboard e reportistica**: target stagionale vs contrattualizzato, sell-through dell'inventario, mix cash/merce, ricavi per categoria, attività commerciali.
10. **Attività e agenda**: chiamate, meeting, task con scadenza e owner.
11. **Recap / ROI per lo sponsor**: report di fine stagione con esposizione erogata.

## 3. Cosa manca tipicamente a un club italiano medio

- Gestione esplicita dei **cambi merce** (fornitore ufficiale, VIK) separata dal cash.
- Legame **inventario ↔ contratti** per sapere in ogni momento quanti minuti LED o skybox restano da vendere.
- **Fulfillment** tracciato: spesso vive in Excel o nelle chat.
- Vista unica **scadenze + incassi + rinnovi**.

## 4. Cosa copre la POC (`index.html`)

| Modulo | Copertura |
|---|---|
| Dashboard | KPI (contrattualizzato vs target, pipeline ponderata, incassato, sell-through, scadenze, fulfillment), grafico incassi mensili, pipeline per fase, mix per tipologia, liste di allarme |
| Pipeline | Kanban drag & drop, valore e probabilità, filtri, generazione contratto alla vittoria |
| Aziende | Database con filtri e scheda 360° (contatti, opportunità, contratti, attività) |
| Contatti | Rubrica con ruolo decisionale |
| Contratti | Stato automatico, cash + merce, piano rate con incassi, deliverables con avanzamento, stato rinnovo |
| Inventario | Rate card con venduto / opzionato / disponibile e valore |
| Attività | Agenda con ritardi, oggi, prossime |
| Dati | Esporta/importa JSON, ripristino demo. Dati salvati nel browser (localStorage) |

## Fonti

- [KORE Software — G2](https://www.g2.com/products/kore-kore-software)
- [KORE vs SponsorshipUnited — SourceForge](https://www.sourceforge.net/software/compare/KORE-Software-vs-SponsorshipUnited)
- [MVP Index vs SponsorCX — SourceForge](https://www.sourceforge.net/software/compare/MVP-Index-vs-SponsorCX)
- [Gartner — Sponsorship management platforms](https://www.gartner.com/reviews/market/sponsorship-management-platforms)
- [Best venue sponsorship tools 2026](https://getboomerang.ai/glossaries/best-venue-sponsorship-tools-2026)
- [wehave — rfp.wiki](https://www.rfp.wiki/vendors/wehave)
- [Lime CRM for sports clubs](https://www.lime-technologies.com/en/products/lime-crm/industries/sports/)
- [Pipedrive — CRMs for sports clubs](https://www.pipedrive.com/en/blog/crms-for-sports-clubs)
- [Lech Poznań su Pipedrive](https://medium.com/softwaresupp/can-pipedrive-be-a-good-fit-for-a-sports-club-crm-implementation-at-lech-pozna%C5%84-4bd22d12ee1a)
- [Microsoft — SportsRM nei club AFL](https://news.microsoft.com/en-au/2017/08/18/microsoft-partner-jaythom-kicks-technology-goals-leading-australian-rules-football-clubs/)
- [Inter — Salesforce customer story](https://www.salesforce.com/eu/customer-success-stories/FC-Internazionale/?bc=WA)
- [SSC Napoli — Var Group](https://www.vargroup.com/Case-Histories/SSC-Napoli-Calcio)
- [Golee — Il Giorno](https://www.ilgiorno.it/economia/golee-aa4437b6)
- [TeamSystem Enterprise CRM](https://www.teamsystem.com/aziende/teamsystem-enterprise-crm/)
- [Optimy — Sponsorship management software features](https://www.optimy.com/blog-optimy/sponsorship-management-software)
- [Sportcal — CRM nello sport](https://www.sportcal.com/features/explainer-how-crm-technology-is-aiding-the-sports-industry/)
