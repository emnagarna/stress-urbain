# CivAlert, site de suivi du projet IFT3150

Site de suivi du projet **CivAlert, cartographie du stress urbain**, réalisé par Emna Garna à l'automne 2026 dans le cadre du cours IFT3150 de l'Université de Montréal, sous la supervision de Louis-Édouard Lafontant.

- **Site en ligne** : https://emnagarna.github.io/stress-urbain/
- **Code du projet** (application mobile, serveur et site des urbanistes) : https://github.com/ceduni/stress-urbain

Le site est construit avec **Zensical**, à partir du modèle fourni pour le cours.

## Pages du site

| Page | Fichier | Contenu |
|---|---|---|
| Vue d'ensemble | `docs/index.md` | Contexte, problématique, objectifs, méthodologie et échéancier |
| Suivi | `docs/suivi.md` | Travail réalisé semaine par semaine, décisions et difficultés |
| Synthèse | `docs/synthese.md` | Études préliminaires, réalisation, évaluation et bilan |
| Références | `docs/references.md` | Sources, données, outils et utilisation de l'intelligence artificielle |

## Lancer le site en local

Prérequis : Python 3.11 ou plus récent.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

Le site est alors accessible à l'adresse http://localhost:8000. Les modifications des fichiers de `docs/` s'affichent automatiquement. Après une modification de `zensical.toml`, il faut relancer `zensical serve`.

## Publication

Le site est publié automatiquement sur GitHub Pages par le workflow `.github/workflows/docs.yml`, à chaque envoi sur la branche `main`.

```bash
git add docs/ zensical.toml
git commit -m "Description du changement"
git push
```

## Structure

```text
.
├── .github/workflows/docs.yml   # Construction et publication sur GitHub Pages
├── docs/                        # Pages du site en Markdown
├── zensical.toml                # Nom du site, navigation et thème
└── requirements.txt             # Dépendances Python (Zensical)
```

## Crédits

Modèle de site fourni par le DIRO pour le cours IFT3150 ([udem-diro/template-projet](https://github.com/udem-diro/template-projet)), sous licence MIT.