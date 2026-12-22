# Home Assistant Kit

Codice pronto all'uso del libro **"Home Assistant: la Casa che Lavora per Te"** — copia-incolla invece di ritrascrivere a mano ogni dashboard e automazione dal libro.

> *"Questo libro non vuole vendere automazioni. Questo libro vende ore risparmiate."*

## Cosa trovi qui

- **`dashboard-01` → `dashboard-10`**: le 10 dashboard Lovelace del Capitolo 21, in formato YAML pronto da incollare in **Impostazioni → Dashboard → Aggiungi dashboard → Modifica in YAML**.
- **`automation-01` → `automation-20`**: le 20 automazioni del Capitolo 22, in formato YAML pronto da incollare in **Impostazioni → Automazioni e scene → Crea automazione → Modifica in YAML**.
- **`automation-21` in poi**: automazioni extra aggiunte dopo l'uscita del libro (vedi sotto).

### Automazioni extra (aggiunte dopo il libro)

| # | Automazione | Si collega a |
|---|---|---|
| 21 | Luce dell'ingresso col buio quando apri la porta | Cap. 13 (luci) e 14.1 (sensori porta) |
| 22 | Avviso quando inizia (e smette) di piovere | Cap. 17.3 (sensore di pioggia) e automazione 6 |
| 23 | Luci che si spengono da sole di notte | Automazione 13 "Buonanotte", in versione automatica |
| 24 | Tablet a muro: carica solo tra 20% e 80% | Cap. 15.6 (prese smart) |
| 25 | Tapparelle giù quando fa buio davvero | Cap. 17.3 (sensore di luce) e automazione 2 |
| 26 | Tapparelle su quando c'è luce | Automazione 14 "Buongiorno" |
| 27 | Irrigazione bloccata per 24 ore dopo la pioggia | Cap. 17 e automazione 6 (usa l'una o l'altra) |
| 28 | Promemoria rifiuti alle 20:30 | Nuova |
| 29 | Controllo del Wi-Fi e di internet | Cap. 12 (rete) |
| 30 | Clima pronto prima di pranzo e cena | Cap. 16 (clima) e automazione 9 |
| 31 | Avviso se manca corrente alla pompa di calore | Cap. 15 (energia) |
| 32 | Tasto smart: 4 pulsanti, 4 luci | Cap. 13 (luci) |
| 33 | Quanto costa ogni lavaggio | Automazione 1 (usa l'una o l'altra) |
| 34 | Allagamento: avviso vocale ripetuto | Automazione 17 e Cap. 20 (voce) |
| 35 | Avviso se un sensore sparisce dalla rete | Automazione 15 |
| 36 | Luci dell'albero di Natale | Automazione 8, stesso principio |
| 37 | Porta aperta: lo dice l'altoparlante | Automazione 4 e Cap. 20 (voce) |
| 38 | Luci del giardino dal tramonto all'alba | Automazione 2 |

Si usano esattamente come quelle del Capitolo 22: copia, incolla e sostituisci le entità di esempio con le tue (Capitolo 23).

Alcune richiedono un helper da creare prima (**Impostazioni → Dispositivi e servizi → Helper**): lo trovi scritto in testa al file. Riguarda le automazioni 6, 27, 30, 31 e 33.

### Correzioni rispetto al libro

- **Automazione 6 (irrigazione)**: la versione stampata sospende l'irrigazione quando piove ma non la riattiva. Usa il file di questo repository, che la riattiva da solo la prima mattina asciutta.

Ogni file include, come commento in testa, il numero e il titolo esatti con cui compare nel libro, così puoi ritrovare subito la spiegazione corrispondente nelle pagine corrispondenti.

Oltre al kit delle 30 dashboard/automazioni, il repository include anche gli altri esempi di codice mostrati nel resto del libro (installazione e capitoli introduttivi):

- **`setup/`**: i comandi per installare Home Assistant Container (Capitolo 8) — `docker-run.sh`, `docker-compose.yml`, `firewall-ufw.sh`.
- **`esempi-capitoli/`**: automazioni introduttive/didattiche mostrate nei capitoli sull'illuminazione, sicurezza ed energia (13.6, 14.4, 16.6) — versioni semplificate, usate nel libro per spiegare un concetto passo passo. Le versioni evolute e pronte all'uso sono nel kit principale (`automation-02`, `automation-09`).

## Come usarlo

1. Trova nel libro l'automazione o la dashboard che ti interessa (Capitolo 21 o 22)
2. Apri il file corrispondente in questo repository
3. Copia il contenuto YAML
4. Incollalo nell'editor YAML di Home Assistant
5. Sostituisci le entità placeholder (es. `light.soggiorno`, `sensor.lavatrice_potenza`) con le tue entità reali — il **Capitolo 23** del libro spiega passo-passo come trovarle e come rinominarle per farle combaciare automaticamente

## Un repository vivo, non uno scatto nel tempo

Questo non è un archivio statico legato all'edizione del libro che hai in mano. Verrà aggiornato nel tempo con:

- correzioni per eventuali cambiamenti futuri nell'interfaccia di Home Assistant
- nuove automazioni e dashboard, oltre al kit base delle 30 incluse nel libro
- script e integrazioni aggiuntive suggerite dai lettori

Se hai un'automazione utile da proporre, apri una **Issue** o una **Pull Request** — il kit cresce anche grazie a chi lo usa davvero in casa propria.

## Licenza

Il codice YAML di questo repository è liberamente utilizzabile e modificabile per uso personale. Il testo del libro resta soggetto ai normali diritti d'autore.
