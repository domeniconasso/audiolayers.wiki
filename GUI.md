# La GUI web

```bash
make gui          # oppure: python -m src.web [--port 8000]
```

Apre su `http://localhost:8000`. Stile bianco minimale (web 1.0 ×
apple), tema chiaro/scuro col ☀/☾ in alto a destra (persistito).

## Tre finestre

- **Colonna centrale** (fissa al centro): i controlli. Ogni parametro ha
  una checkbox: spento = default del motore, nello YAML non compare.
  Slider + campo numerico scrivibile a mano (il campo accetta anche
  valori oltre lo slider, fino ai bounds veri del motore). Click sul
  nome → spiegazione nel riquadro a destra.
- **Inviluppi** (sinistra, bottone `inviluppi`): ogni curva attiva è una
  corsia col suo nome sopra. Click aggiunge un punto, trascina sposta,
  doppio click/destro rimuove. Campi `min … max` ridefiniscono il range
  di lavoro **rimappando i valori reali**; `reset` riporta curva piatta
  al default; `fisso` torna scalari. Larghezza trascinabile.
- **DAW** (destra, bottone `daw`): il render con forma d'onda ↔
  **spettrogramma** (toggle `onda`/`spettro`), righello dei secondi,
  playhead sincronizzato, click per fare seek, play/pausa. Larghezza
  trascinabile.

## Le definizioni arrivano dal motore

I controlli si generano da `/api/params` (catalogo unico: bounds, enum,
default, env-abilità, spiegazioni). Solo i parametri che il motore sa
modulare nel tempo hanno il bottone `env`.

## Modalità

- **Grano continuo ↔ modalità ritmica**: selettore in testa al layer.
  Ritmica = `bpm` (envelope-abile: accelerando/ritardando) + `pattern`
  in frazioni di semibreve. Mutuamente esclusive, la GUI lo garantisce.
- **solo / mute** accanto al selettore.
- **download (dig)**: toggle sotto i pulsanti — popola il pool da
  Internet Archive prima del render (sezione `digger` per layer:
  licenza, collection, subject, query Lucene, formati).

## Terminale e render

Il render parte come job in background: la barra in basso mostra lo
stato, il **terminale a tendina** (sopra la barra) mostra in tempo reale
l'output vero del motore — picco, seed generati, progresso del dig,
warning. A fine job: player integrato + `scarica wav`.

## YAML round-trip

`esporta yaml` scarica la partitura corrente; `importa yaml` carica una
partitura esistente e ne posiziona i valori nei controlli giusti
(envelope inclusi). Le partiture di `scores/` si aprono così.
