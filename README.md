# Fine-tuning de Qwen pour classer des t?ches

**Adapter Qwen2.5-1.5B-Instruct avec LoRA et comparer ses r?sultats avant et apr?s entra?nement.**

Ce projet p?dagogique classe des descriptions de t?ches en fran?ais et g?n?re un objet JSON :

```json
{"categorie": "bug", "priorite": "haute", "bloquant": true}
```

Les notebooks et les donn?es utilisent la cl? `categorie` pour la cat?gorie.

## D?marrage

```powershell
git clone https://github.com/dounia1230/Fine-Tuning-LLM.git
cd Fine-Tuning-LLM
uv sync --locked
uv run --locked --with jupyterlab --with ipykernel jupyter lab classification_lora_complet.ipynb
```

Pr?requis : Python 3.11 ou plus et [uv](https://docs.astral.sh/uv/getting-started/installation/).
S?lectionnez le noyau Python de l'environnement lanc?, puis ex?cutez les cellules dans
l'ordre depuis la racine du d?p?t. Le premier chargement t?l?charge le mod?le depuis
Hugging Face ; pr?voyez plusieurs Go pour les poids, checkpoints et sauvegardes.

Un GPU CUDA est recommand?. Les notebooks utilisent BF16 si le GPU le prend en charge,
sinon FP32. Le CPU est possible mais lent. Les cellules de configuration proposent
?galement un mod?le Qwen plus petit si votre mat?riel est limit? ; conservez le m?me
mod?le pour toute la comparaison avant/apr?s.

Sur Colab, importez le notebook et les deux fichiers JSONL, activez un GPU, d?commentez
la cellule d'installation puis red?marrez le noyau.

## Choisir un notebook

| Notebook | Usage |
|---|---|
| [classification_lora_complet.ipynb](./classification_lora_complet.ipynb) | Parcours autonome : ?valuation initiale, SFT avec LoRA, comparaison, sauvegarde et fusion |
| [01_evaluation_modele_base.ipynb](./01_evaluation_modele_base.ipynb) | ?tape 1 d?taill?e : pr?diction pas ? pas et ?valuation du mod?le de base |
| [02_finetuning_lora.ipynb](./02_finetuning_lora.ipynb) | ?tape 2 d?taill?e : entra?nement, rechargement de l'adaptateur, comparaison et fusion |

Choisissez le notebook complet ou suivez les ?tapes `01` puis `02`.
L'?tape `01` sauvegarde `resultats_base.json`. L'?tape `02` relit ce fichier s'il existe,
sinon elle recalcule la r?f?rence. Supprimez ou r?g?n?rez ce rapport si vous changez
le mod?le, les donn?es ou les param?tres d'?valuation.

`main.py` est le point d'entr?e Python initial ; la classification s'ex?cute dans les notebooks.

## Donn?es et sortie JSON

| Fichier | Usage | Exemples |
|---|---|---:|
| [train.jsonl](./train.jsonl) | Entra?nement de l'adaptateur | 24 |
| [val.jsonl](./val.jsonl) | ?valuation avant/apr?s et s?lection du checkpoint | 7 |

Chaque ligne JSONL contient une conversation `messages` avec trois r?les : `system`,
`user` et `assistant`. Le message utilisateur d?crit la t?che ; le message assistant
contient la r?ponse JSON attendue sous forme de cha?ne de caract?res.

Les notebooks lisent `val.jsonl`. Si votre fichier s'appelle `validation.jsonl`, modifiez
`VAL_FILE` dans la cellule de configuration.

| Champ | Valeurs attendues |
|---|---|
| `categorie` | `developpement`, `bug`, `reunion`, `redaction`, `analyse_donnees`, `administratif`, `support_client`, `autre` |
| `priorite` | `haute`, `moyenne`, `basse` |
| `bloquant` | Bool?en JSON : `true` ou `false` |

## Entra?nement et comparaison

1. Charger `Qwen/Qwen2.5-1.5B-Instruct` et ?valuer le mod?le de base sur `val.jsonl`.
2. Pr?parer les donn?es au format prompt/completion et entra?ner un adaptateur LoRA.
3. Sauvegarder l'adaptateur et le tokenizer, puis les recharger avec le mod?le de base.
4. R??valuer sur les m?mes exemples avec les m?mes crit?res et comparer les scores.
5. Fusionner l'adaptateur dans le mod?le de base, sauvegarder et recharger le mod?le fusionn?.

Les principaux r?glages des notebooks d'entra?nement sont :

| Param?tre | Valeur par d?faut |
|---|---|
| Mod?le | `Qwen/Qwen2.5-1.5B-Instruct` |
| Graine | `42` |
| ?poques | `5` |
| Longueur maximale | `512` tokens |
| G?n?ration | Gloutonne, `64` nouveaux tokens maximum |
| LoRA | Rang `16`, alpha `32`, dropout `0.05`, cibles `all-linear` |
| Apprentissage | Taux `2e-4`, batch `4`, accumulation `2` |

Le meilleur checkpoint est s?lectionn? selon la loss de validation. La comparaison
utilise le JSON strict, le JSON extrait, l'exactitude de chaque champ et `exact`
(les trois champs corrects apr?s extraction). Les r?ponses inexploitables comptent
comme des ?checs ; les ?carts sont affich?s en points de pourcentage.

## Fichiers produits

| Chemin | Contenu |
|---|---|
| `resultats_base.json` | Scores de r?f?rence du mod?le de base |
| `checkpoints/` | Checkpoints d'entra?nement |
| `adaptateur/` | Poids LoRA, configuration et tokenizer |
| `modele_fusionne/` | Poids complets du mod?le fusionn? et tokenizer |

Les sauvegardes sont exclues de Git. L'adaptateur n?cessite le m?me mod?le de base ;
le mod?le fusionn? se recharge directement avec Transformers.
Les chemins sont fixes : changez-les pour conserver plusieurs exp?riences s?par?es.

## V?rification et limites

Le d?p?t ne contient pas de suite de tests automatis?s. Ex?cutez les cellules pour
?valuer les mod?les, inspecter les erreurs et comparer les r?sultats apr?s rechargement
et fusion. Certains notebooks contiennent des sorties d'ex?cutions pr?c?dentes :
relancez-les pour obtenir les r?sultats correspondant ? votre configuration.

Les jeux fournis sont petits et la validation sert aussi ? s?lectionner le checkpoint.
Utilisez un jeu de test ind?pendant pour une ?valuation finale. Le fine-tuning ne garantit
ni une am?lioration des scores ni un JSON toujours valide ; validez les r?ponses avant
de les consommer dans une application.
