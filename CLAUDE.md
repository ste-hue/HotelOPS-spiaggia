# Spiaggia - BI Spiaggia e Riconciliazione Cassa

## GOAL
Business Intelligence per stabilimento balneare (Panorama Beach):
- Riconciliazione vendite POS (Moolty) vs prenotazioni online (Spiaggie.it)
- Gap analysis: incassato effettivo vs revenue teorico da prenotazioni
- Tracking chiusura prenotazioni non pagate
- KPI dashboard giornaliero e storico

## FILE STRUTTURA
```
.quickenv            # Identificativo: "hotelops_spiaggia"
notebooks/           # (vuoto - contenuto rimosso ago 2025, preservato in git history)
```

## COMPONENTI ORIGINALI (in git history)
```
estrazione_consumi/
└── sistema_consumi_ottimizzato.py  # Automazione estrazione vendite giornaliere
                                     # launchd alle 02:00, aggiorna Google Sheets

notebooks/
├── monitor_YYYY-MM-DD.py           # Dashboard giornaliero KPI (Excel + PDF)
└── monitor_closure.py              # Tracking chiusura prenotazioni non pagate

chiusura/
└── extract_formulas.py             # Reverse-engineering formule Excel "NUOVO MASTER"

gap_daily.py                        # Confronto revenue teorico vs effettivo
```

## FONTI DATI
**Moolty (POS):**
- `prodotti/prodotti_YYYY-MM-DD.xlsx` — vendite per prodotto
- `totali/totali_YYYY-MM-DD.xlsx` — riepilogo cassa giornaliero
- `primanota/primanota_YYYY-MM-DD.xlsx` — prima nota

**Spiaggie.it (Prenotazioni online):**
- `prenotazioni_online_full.csv` — storico completo (separatore `;`, decimale `,`)
- `non_pagati_online_full.csv` — prenotazioni non pagate
- `snap_non_pagati/` — snapshot giornalieri aperti

## LOGICA GAP ANALYSIS
```
Revenue Teorico = Σ prenotazioni che si sovrappongono al giorno
Revenue Effettivo = Totale incassi POS (Moolty)
Gap = Teorico - Effettivo
```

## INTEGRAZIONE
- Google Sheets pubblico per consumi giornalieri
- Automazione macOS launchd (02:00 AM)
- Output: Excel + PDF dashboard

## STATO
- Codice rimosso dalla working directory (ago 2025)
- Tutto preservato in git history (commit pre-791e421)
- Modulo in stato minimale/archivio
