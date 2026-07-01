# ADR 0001 - Project Architecture

## Decisione
Il progetto MorningAI utilizza una struttura a layer:

- app/ → codice applicativo
- infrastructure/ → Docker e servizi
- dags/ → pipeline Airflow
- data/ → dati generati
- docs/ → documentazione

## Motivazione
Separazione chiara tra codice, infrastruttura e dati per migliorare manutenzione e scalabilità.

## Alternative considerate
- struttura monolitica
- infrastruttura dentro app/

Scartate per mancanza di scalabilità.

## Stato
Accettata