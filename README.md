# Denominazioni del vino italiano (DOCG, DOC, IGT)

Tutte le denominazioni del vino italiano, regione per regione, dagli elenchi ufficiali del Ministero dell'agricoltura (MASAF): 79 DOCG, 332 DOC e 111 IGT.

Per le denominazioni con una scheda su [WikiVino](https://wikivino.it) ci sono anche il tipo di vino, i vitigni con le percentuali previste dal disciplinare, la zona di produzione e le tipologie (Riserva, Passito, Spumante...). Ogni dato delle schede è verificato sul disciplinare di produzione in vigore.

## File

- `denominazioni.csv`: una riga per denominazione
- `denominazioni.json`: gli stessi dati in JSON

| Colonna | Descrizione |
|---|---|
| nome | Nome ufficiale della denominazione |
| nomiAlternativi | Altri nomi ammessi, separati da punto e virgola |
| categoria | DOCG, DOC o IGT |
| regioni | Regione o regioni di produzione |
| province | Provincia autonoma (Bolzano o Trento), solo in Trentino-Alto Adige |
| tipo | Tipo di vino prevalente: rosso, bianco, rosato, spumante, dolce o vari |
| vitigni | Vitigni previsti dal disciplinare, con le percentuali |
| zona | Zona di produzione |
| tipologie | Tipologie previste |
| url | Pagina della scheda su WikiVino |

I conteggi aggiornati sono su [wikivino.it/quante-denominazioni](https://wikivino.it/quante-denominazioni). Come sono raccolti e verificati i dati: [wikivino.it/metodo](https://wikivino.it/metodo).

## Esempi d'uso

Il CSV è in UTF-8 con BOM, così Excel mostra bene gli accenti. In Python va letto con `encoding="utf-8-sig"`, altrimenti la prima colonna si chiama `﻿nome`.

```python
import pandas as pd

df = pd.read_csv("denominazioni.csv", encoding="utf-8-sig")

# Le DOCG del Veneto
df[(df.categoria == "DOCG") & df.regioni.str.contains("Veneto")].nome.tolist()
```

Nel JSON l'elenco è sotto la chiave `denominazioni`; `regioni`, `province` e `nomiAlternativi` sono liste.

```sh
# Le DOCG del Veneto
jq -r '.denominazioni[] | select(.categoria == "DOCG" and (.regioni | index("Veneto"))) | .nome' denominazioni.json

# Le denominazioni che prevedono il Nebbiolo
jq -r '.denominazioni[] | select(.vitigni // "" | test("Nebbiolo")) | "\(.categoria)\t\(.nome)"' denominazioni.json
```

Per le denominazioni senza scheda, `tipo`, `vitigni`, `zona`, `tipologie` e `url` sono vuoti nel CSV e `null` nel JSON.

## Licenza

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.it): puoi usare i dati liberamente, anche per scopi commerciali, citando WikiVino con un link a https://wikivino.it.

È una sintesi a scopo di studio: fa fede il disciplinare di produzione in vigore.

---

English: every Italian wine appellation (DOCG, DOC, IGT) from the official MASAF lists, with grape varieties, production area and styles verified on the production rules. Data in Italian, CC BY 4.0, source https://wikivino.it.
