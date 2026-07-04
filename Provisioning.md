# Provisioning del pool (`--dig`)

Il pool di un layer è una cartella di file audio. Con `--dig` (CLI) o
col toggle `download (dig)` (GUI), audiolayers **popola il pool da
Internet Archive** prima del render, usando
[archivedigger](https://github.com/MU-prj/archivedigger) come libreria.

## Come decide cosa scaricare

1. **Analisi**: costruisce la stessa sequenza di frammenti del render
   (stesso seed) e ne ricava i requisiti — *quanti* file servono (1 per
   frammento) e *quanto* devono durare (almeno il frammento più lungo,
   al massimo 10 s).
2. **Idempotenza**: conta i file già idonei nel pool e scarica solo la
   differenza. Rilanciare non riscarica nulla.
3. **Shortfall**: se l'archivio non copre il fabbisogno, warning chiaro
   (`ATTENZIONE: ...`) e il render procede — la selezione cicla sui file
   disponibili.

## Orientare la ricerca

Blocco opzionale `provision` nel layer:

```yaml
provision:
  search:
    license: cc                       # default
    collection: [nome-collection]
    subject: [nature, ambient]
    query: 'format:("WAVE" OR "Flac")'  # item-level, alza molto la resa
  files:
    prefer:
      - [Flac, WAVE, AIFF]            # default: solo lossless, niente mp3
```

Senza blocco valgono i default (licenza `cc`, formati lossless). I campi
quantitativi (`max_items`, durate min/max, `max_files_per_item`) sono
**calcolati** dall'analisi: non si dichiarano.

## Consigli pratici

- La resa di file lossless corti su IA è bassa col search generico:
  la `query` item-level sui formati (`format:("WAVE" OR "Flac")`) la
  alza di molto.
- Verifica i nomi delle collection: una collection inesistente = zero
  risultati, in silenzio.
- Evoluzioni pianificate (selezione file configurabile, margini
  automatici): issue [#8](https://github.com/domeniconasso/audiolayers/issues/8).
