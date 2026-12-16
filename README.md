# Fahimtu : sons

Les packs de sons de l'appli [Fahimtu](https://github.com/JibrilFr/fahimtu) (vocabulaire du Coran), publiés dans les **Releases** de ce dépôt. L'appli les télécharge à la demande (Réglages → Téléchargements).

Ce dépôt ne contient que des sons tiers, préparés par les scripts de `pipeline/audio/` du dépôt principal. Il est séparé du code pour que l'appli ne soit jamais bloquée si un ayant droit demande le retrait d'un son.

| Pack | Contenu | Source |
|---|---|---|
| Alphabet | Les 28 lettres avec les voyelles a, i, ou (84 sons) | Dataset [Pelafalan Huruf Hijaiyah](https://huggingface.co/datasets/Reinjin/Pelafalan_Huruf_Hijaiyah) (AFL-3.0) |
| Mots | Un court extrait récité par mot du Coran | Récitation de Mishary Rashid Alafasy (via [EveryAyah](https://everyayah.com)), découpée avec le minutage de [quran.com](https://quran.com) |

`packs.json` liste la dernière version de chaque pack (adresse, taille, empreinte SHA-256) : l'appli s'en sert pour proposer les mises à jour.

Un problème avec un son, ou une demande de retrait : fahimtu.rule960@passmail.com.
