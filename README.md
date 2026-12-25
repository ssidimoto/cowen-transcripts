# Transcriptions de la chaîne YouTube @benjaminjcowen (Into The Cryptoverse)

Transcriptions des vidéos classiques (ni lives ni shorts), faites en local avec faster-whisper `large-v3-turbo`.

| Fichier | Contenu |
|---|---|
| `videos.parquet` | 1 ligne par vidéo (2563) : métadonnées YouTube, texte complet (`text`), réglages Whisper (`whisper_*`), colonnes `manifest_*` |
| `segments.parquet` | 1 ligne par segment Whisper (101 762) : `video_id, seg_idx, start, end, text, avg_logprob, compression_ratio, no_speech_prob` |
| `txt/AAAA/*.txt` | 1 fichier lisible par vidéo : en-tête, chapitres, paragraphes horodatés |
| `catalogue.csv` | vue plate de `videos.parquet`, sans texte ni JSON |

## À savoir

- Couverture : du 2019-09-20 au 2026-11-21. 2 vidéos ont un texte vide et 8 ont moins de 100 mots.
- 48 vidéos annoncent un invité dans le titre (`guest_hint`) : les locuteurs ne sont pas distingués.
- `manifest_status` concerne les sous-titres YouTube (souvent `pending`) ; l'état de la transcription Whisper est `manifest_whisper_status`.
- Horodatage à la précision du segment (environ 27 s en moyenne), pas du mot.
- La transcription est automatique : erreurs et boucles d'hallucination possibles (`n_seg_compression_gt_2_4`).
- `content_start`, `content_end`, `flag_lt100_words` et `guest_hint` sont des indicateurs heuristiques.
- La clé `url` de premier niveau de `info_json` (URL de flux signée, temporaire) a été retirée.
- Les pistes audio ne sont pas incluses (les colonnes `audio_*` décrivent les fichiers d'origine).

## Droits

Le contenu des vidéos appartient à son auteur. Aucune licence de réutilisation n'est accordée ici.
