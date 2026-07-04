# audiolayers

Motore granulare dichiarativo: scrivi una **partitura YAML** (o usi la
**GUI web**), il motore la trasforma in un file audio stereo. Layer che
si sommano, grani con tendency mask alla Truax, envelope su quasi ogni
parametro, riproducibilità totale via seed, e provisioning automatico
del materiale sonoro da Internet Archive.

## Pagine

- **[Manuale](Manuale)** — il manuale completo: concetti, primo render,
  come scrivere una partitura, errori, test.
- **[Riferimento YAML](Riferimento-YAML)** — ogni chiave della
  partitura, con bounds e default.
- **[Riferimento CLI](Riferimento-CLI)** — `python -m src.main`,
  formati, `--dig`, GUI.
- **[GUI](GUI)** — l'interfaccia web: tre finestre, envelope, terminale,
  digger.
- **[Provisioning (dig)](Provisioning)** — il pool che si popola da solo
  via archivedigger.

## Partenza rapida

```bash
git clone https://github.com/domeniconasso/audiolayers
cd audiolayers
python -m venv .venv && .venv/Scripts/pip install -r requirements.txt
make gui        # GUI su http://localhost:8000
# oppure:
python -m src.main scores/stream-crescente.yaml -o out.wav --dig
```
