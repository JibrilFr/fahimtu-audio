# Fahimtu : sons

Les packs de sons de l'appli [Fahimtu](https://github.com/JibrilFr/fahimtu) (vocabulaire du Coran), publiés dans les **Releases** de ce dépôt. L'appli les télécharge à la demande (Réglages → Sons hors ligne).

Ce dépôt ne contient que des sons tiers, préparés par les scripts de `pipeline/audio/` du dépôt principal. Il est séparé du code pour que l'appli ne soit jamais bloquée si un ayant droit demande le retrait d'un son.

| Pack | Contenu | Source |
|---|---|---|
| Alphabet | Les 28 lettres avec les voyelles a, i, ou (84 sons) | Dataset [Pelafalan Huruf Hijaiyah](https://huggingface.co/datasets/Reinjin/Pelafalan_Huruf_Hijaiyah) (AFL-3.0) |
| Noms des lettres | Le nom de chacune des 28 lettres : alif, bâ', tâ'… (28 sons) | Enregistrement d'Ibraheem alex sur Wikipédia en arabe, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%D8%AD%D8%B1%D9%88%D9%81_%D8%A7%D9%84%D8%A3%D8%A8%D8%AC%D8%AF%D9%8A%D8%A9_%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9_Arabic_alphabet.ogg) (GFDL 1.2 ou ultérieure ; distribué sous la GFDL 1.3), découpé en un fichier par lettre et normalisé. Crédits et texte de la licence dans le zip (`noms/CREDITS.txt`, `noms/LICENCE-GFDL-1.3.txt`) |
| Mots | Chaque mot de deux façons : dans son verset (avec 2 mots avant et 1 après), et seul | Dans le verset : récitation de Mishary Rashid Alafasy (via [EveryAyah](https://everyayah.com)), découpée avec le minutage de [quran.com](https://quran.com). Seul : [QuranHive](https://huggingface.co/datasets/quranhive/quran_word_by_word_audio) (CC BY 4.0), converti en mono |
| Mots du Coran | Les 77 429 mots du Coran, chacun prononcé seul. Un fichier par sourate (Release `mots-coran-v1`), dont l'appli ne lit que le mot ou le verset écouté | [QuranHive](https://huggingface.co/datasets/quranhive/quran_word_by_word_audio) (CC BY 4.0), converti en mono et regroupé par sourate |

`packs-2.json` liste la dernière version de chaque pack (adresse, taille, empreinte SHA-256) : l'appli s'en sert pour proposer les mises à jour. `packs.json` est gardé pour les versions de l'appli jusqu'à la 0.6.0.

Un problème avec un son, ou une demande de retrait : fahimtu.rule960@passmail.com.
