# Long Life Hack — Beautiful Hack 2026

> Repository del team per la challenge **Long Life Hack** della **Beautiful Hack 2026**.
> Il progetto nasce durante l'hackathon. In questo repo, prima dell'evento, ci sono **solo documentazione, regole e ricerca**: niente codice né prototipi (vedi [FAQ](#faq-importanti)).

---

## 1. L'evento

| | |
|---|---|
| **Nome** | Beautiful Hack 2026 — *Designing the future of healthcare with AI* |
| **Dove** | MAXXI – Museo nazionale delle arti del XXI secolo, Roma (in presenza) |
| **Quando** | 1–2 dicembre 2026 (due challenge, una per giorno) |
| **Giorno 1** | Challenge *"Cure più veloci e sicure"* |
| **Giorno 2 (la nostra)** | **Long Life Hack** — 2 dicembre 2026 |
| **Ideato da** | Beautiful Minds, il Festival dell'innovazione del Corriere della Sera |
| **Organizzazione tecnica** | Codemotion |
| **Promotori delle challenge** | Lilly e Fondazione MSD (⚠️ per regola n. 2 **non vanno citati né promossi nel prodotto**) |
| **Bonus** | Chi partecipa riceve il biglietto per #CodemotionRoma del 12 marzo |
| **Pagine ufficiali** | [Challenge Long Life Hack](https://go.codemotion.com/beautiful-hack-2026/hackathon-long-life-hack/) · [Beautiful Hack 2026](https://go.codemotion.com/beautiful-hack-2026/) |

> ⚠️ Le pagine ufficiali non erano raggiungibili dall'ambiente in cui ho preparato questo file. Data, luogo e promotori vengono da ricerca web e da post pubblici. **Prima di partire, controlla sulla pagina ufficiale gli orari, l'agenda, la dimensione dei team, la modalità di consegna (repo, video, pitch) e i premi.**

### Il tema della challenge
**Prevenzione per una popolazione che vive sempre più a lungo.** Gli assi sono tre:
- **cura di comunità**: rete sociale, contrasto all'isolamento, caregiver;
- **sistema sanitario e primi passi**: orientamento ai servizi SSN, screening, vaccinazioni, medico e farmacia;
- **abitudini sane quotidiane**: alimentazione, attività fisica, socialità.

Il contesto in numeri (dettagli e link in [`docs/RISORSE.md`](docs/RISORSE.md)):
- in Italia il **46,3% degli over 65 ha almeno una malattia cronica** (Osservasalute 2025);
- il **14% degli over 65 è a rischio isolamento sociale**, che sale al **32% tra gli over 85** (PASSI d'Argento 2023-24);
- **solo il 9% degli over 65 mangia "five a day"** e il 56% è in eccesso ponderale (PASSI/PdA 2022-23);
- **più di 1 italiano su 2 non aderisce agli screening oncologici** (ONS 2025);
- nel 2050 **1 residente su 3 avrà più di 65 anni** e gli over 65 che vivono soli saranno **circa 6,6 milioni** (ISTAT).

---

## 2. Le regole (vincolanti)

| # | Regola | Cosa significa per noi in pratica |
|---|---|---|
| 1 | **Non commerciali**: niente modelli di business, pubblicità, vendita, intermediazione o raccolta dati a fini di marketing | Niente pricing, niente ads, niente tracking o analytics di marketing, niente lead generation |
| 2 | **Senza marchi**: nessuna promozione di aziende, prodotti o brand, inclusi promotori e partner. Nessun nome commerciale di farmaci o prodotti sanitari | Nella UI e nei contenuti niente loghi o brand. I farmaci si nominano solo con categorie generiche, e comunque è meglio evitarli |
| 3 | **Open source**: il codice va pubblicato su GitHub con una licenza che esclude l'uso commerciale | Aggiungere un `LICENSE` non commerciale (vedi §5) e rendere il repo **pubblico** a fine giornata |
| 4 | **Non diagnostiche**: le soluzioni informano, orientano, ricordano e collegano. Non fanno diagnosi, non stimano il rischio individuale e non interpretano sintomi o parametri clinici | **Niente risk score personali**, niente symptom checker, niente lettura di pressione, glicemia, ecc. Le parole chiave sono **informare, orientare, ricordare, collegare** |
| 5 | **Accanto al medico e al farmacista, mai al loro posto**: per ogni dubbio rimandano a loro o ai servizi del SSN. In emergenza rimandano al **112** | Mettere sempre in evidenza un pulsante o un banner "Chiedi al medico o al farmacista" e "Emergenza → 112" |
| 6 | **Nessun intervento sui farmaci**: non suggeriscono, confrontano, dosano, modificano o sospendono farmaci, integratori o vaccini | Niente promemoria con dosaggi suggeriti dall'app e niente consigli su integratori. Sui vaccini al massimo si informa sul calendario ufficiale e si rimanda al medico o all'ASL |
| 7 | **Nessuna scorciatoia**: non aiutano ad aggirare le valutazioni di sicurezza ed efficacia né a ottenere farmaci non autorizzati o senza ricetta. Non vendono, non indicano dove comprare un farmaco e non confrontano prezzi | Niente e-commerce, niente "farmacia più economica", niente prezzi |
| 8 | **Fonti ufficiali, dati aperti o sintetici**: nessun dato sanitario reale. Demo e giochi usano siti simulati e nessun sito reale viene accusato pubblicamente | Seed con **dati sintetici** (persone finte), statistiche solo da fonti ufficiali e citate. Nella demo usare siti o servizi simulati |

### Checklist di conformità (da ripassare prima della demo)
- [ ] Nessun brand o logo di aziende, farmaci o partner nell'app, nelle slide e nel video
- [ ] Nessuna funzione che produca una diagnosi, un punteggio di rischio o un'interpretazione di sintomi o valori
- [ ] Nessuna indicazione su farmaci, integratori o vaccini (dosi, scelte, confronti)
- [ ] Rimando a medico, farmacista o SSN sempre visibile, e **112** per le emergenze
- [ ] Dati solo sintetici e fonti ufficiali citate in app e nel README
- [ ] Nessuna raccolta dati a fini di marketing e nessun modello di business
- [ ] Repo pubblico con licenza non commerciale

---

## 3. Come vengono valutati i progetti

La giuria è composta da rappresentanti del promotore, di Beautiful Mind, di Codemotion ed esperti del settore.

| Criterio | Cosa guardano | Come lo colpiamo |
|---|---|---|
| **Attinenza alle challenge** | Quanto la soluzione risponde alla sfida scelta e ne rispetta le regole | Checklist §2, tema "prevenzione + longevità" esplicito |
| **Impatto** | Quanto risponde a un bisogno reale delle persone | Partire da un dato ufficiale (es. isolamento al 14%) e da una persona tipo |
| **Accessibilità** | Quanto è facile da usare, anche per chi ha poca dimestichezza con il digitale | Font grandi, contrasto alto, pochi tap, voce o testo semplice, niente login complicati, WCAG AA |
| **Qualità tecnica** | Solidità del prototipo, scalabilità, uso della tecnologia | Prototipo **funzionante dal vivo**, architettura pulita, uso sensato dell'AI |
| **Presentazione** | Chiarezza del pitch, del video e della demo | Storia di una persona, demo in 3 minuti, video di backup registrato |

---

## FAQ importanti

- **Posso preparare qualcosa prima?** Sì: leggere la challenge, studiare il tema, confrontarsi col team, arrivare con idee e **strumenti già installati**. Ma **non si possono presentare codice o prototipi sviluppati prima**. Si possono usare liberamente librerie, framework, API, strumenti open source e assistenti di AI generativa.
- **Vincoli su linguaggi e tecnologie?** Nessuno, anche no-code e AI generativa. Però a fine giornata serve un **prototipo funzionante da mostrare dal vivo**: slide e mockup statici non bastano. Conviene usare tecnologie che conosciamo bene.
- **A chi appartiene il progetto?** Al team. A fine giornata il codice viene pubblicato su un repository pubblico (GitHub o altri) con licenza non commerciale.

---

## 4. Metodo di lavoro: spec-driven + memory bank

```
.
├── README.md               ← questo file (regole, evento, criteri)
├── docs/
│   └── RISORSE.md          ← riassunto delle fonti ufficiali, divise per sito
├── memory-bank/            ← contesto persistente per l'AI e per il team
│   ├── projectbrief.md     ← vincoli e obiettivo (già compilato con le regole)
│   ├── productContext.md   ← problema, utenti, dati di contesto (già precompilato)
│   ├── activeContext.md    ← su cosa stiamo lavorando ora (da compilare all'evento)
│   ├── systemPatterns.md   ← architettura e decisioni (da compilare all'evento)
│   ├── techContext.md      ← stack e setup (da compilare all'evento)
│   └── progress.md         ← fatto, da fare, timeline della giornata
└── specs/
    └── _TEMPLATE.md        ← template per ogni feature (requisiti → design → task)
```

**Flusso consigliato durante l'hackathon**
1. **Mattina, circa 45 min**: scegliere il problema e la persona tipo, quindi compilare `productContext.md` e `activeContext.md`.
2. Scrivere **1–3 spec** in `specs/` copiando `_TEMPLATE.md`. Ogni spec contiene la sezione "Conformità regole".
3. Implementare spec per spec e aggiornare `progress.md` dopo ogni blocco.
4. **2 ore prima della fine**: feature freeze, poi demo, video di backup, README finale, licenza e repo pubblico.

---

## 5. Da preparare stasera (consentito)

- [ ] Strumenti installati: editor, runtime, CLI di deploy, account GitHub
- [ ] Decidere lo stack che conosciamo meglio
- [ ] Scegliere la licenza non commerciale. Opzioni tipiche: **PolyForm Noncommercial 1.0.0** (pensata per il software) oppure **CC BY-NC 4.0** (più nota, ma pensata per i contenuti)
- [ ] Leggere [`docs/RISORSE.md`](docs/RISORSE.md) e scegliere 2–3 dati "di impatto" per il pitch
- [ ] 2–3 idee candidate (solo idee, niente codice), una per asse: comunità, sistema, abitudini
- [ ] Verificare sulla pagina ufficiale: orari, dimensione team, formato di consegna (video? durata del pitch?), modalità di submission

---

## Licenza

Da definire all'evento: deve essere una licenza **che esclude l'uso commerciale** (regola n. 3).
