# next-podcast-1: archivio audio dei podcast

Qui stanno gli MP3 dei podcast di Next Generation Business (https://nextgenerationbusiness.it). Stanno fuori dal repository del sito
perché GitHub non pubblica un sito più grande di 1 GB.

- Gli audio li mette `scripts/podcast/prepara.cjs` del repository del sito (LandingVerona), in `audio/` e `audio/bandi/`.
  **Non si aggiungono, non si rinominano e non si tolgono a mano**: il registro del sito (`podcast/dati.json`) ne tiene
  l'indirizzo e il peso.
- `archivio.json` dice l'indirizzo pubblico di questo archivio: https://amissori-coder.github.io/next-podcast-1
- Il sito di questo repository si pubblica dal ramo `main` (Settings > Pages). Sopra i 900 MB di audio qui non entra più
  niente: se ne apre un altro. Gli audio già pubblicati restano qui.

Le regole sono nel repository del sito, in `scripts/podcast/README.md`.
