<p align="center"><img src="banner.svg" alt="Analyse e-commerce Olist" width="100%"></p>

Olist est une marketplace brésilienne qui a publié ses données de commandes de 2016 à 2018. Je m'en suis servi dans le cadre d'un cours d'analyse de données pour répondre à quatre questions qu'un responsable e-commerce pourrait se poser. Le projet est encore en cours.

L'étude de cas est sur [mon portfolio](https://portfolio-ay-kh.netlify.app/project-olist.html).

## Les questions

| Question | Méthode |
|---|---|
| Quelles catégories de produits rapportent le plus ? | `groupby` et `pivot_table` |
| Comment évolue le chiffre d'affaires mois par mois entre 2016 et 2018 ? | Analyse temporelle avec `resample` |
| Une livraison lente fait-elle baisser la note des clients ? | Corrélation et boxplot |
| Quels États brésiliens achètent le plus ? | Agrégation par État |

## Organisation du dépôt

```
projet-analyse-ecommerce/
├── data/
│   ├── raw/                  fichiers CSV Olist bruts (à télécharger, voir plus bas)
│   └── master_clean.csv      table jointe et nettoyée, créée par le premier notebook
├── notebooks/
│   ├── 01_nettoyage.ipynb    nettoyage, jointures et nouvelles colonnes
│   └── 02_analyse.ipynb      exploration, graphiques et réponses aux questions
├── outputs/
│   └── figures/              graphiques exportés en PNG
├── requirements.txt          dépendances Python
└── README.md
```

## Lancer les notebooks

Clonez le dépôt et installez les dépendances dans un environnement virtuel :

```bash
git clone https://github.com/AkhyRider/projet-analyse-ecommerce.git
cd projet-analyse-ecommerce
python -m venv .venv
source .venv/bin/activate        # sous Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

Les données ne sont pas dans le dépôt. Téléchargez les fichiers CSV du [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) sur Kaggle (un compte gratuit suffit) et placez-les dans `data/raw/`.

Lancez ensuite `jupyter lab` et exécutez `01_nettoyage.ipynb` avant `02_analyse.ipynb` : le premier crée `data/master_clean.csv`, le second les graphiques de `outputs/figures/`. Pour vérifier qu'un notebook tourne de bout en bout, utilisez « Restart Kernel and Run All Cells ».

## Les graphiques

![Chiffre d'affaires mensuel](outputs/figures/fig2_ca_mensuel.png)

![Les 10 catégories qui rapportent le plus](outputs/figures/fig1_top10_categories_ca.png)

![Délai de livraison et satisfaction](outputs/figures/fig3_delai_satisfaction.png)

![Chiffre d'affaires par État](outputs/figures/fig5_performance_etats.png)

## Ce qui en ressort

| Indicateur | Valeur |
|---|---|
| Commandes livrées analysées | environ 96 000 |
| Période | octobre 2016 à août 2018 |
| Chiffre d'affaires | plus de 13,5 millions de réals |
| Panier moyen | environ 140 réals |
| Note moyenne | 4,07 sur 5 |
| Catégorie qui rapporte le plus | santé et beauté (`health_beauty`) |
| État qui achète le plus | São Paulo, avec environ 40 % du chiffre d'affaires |

## Les limites de l'analyse

- 22 mois de données, c'est court pour parler de saisonnalité sur plusieurs années.
- Il n'y a pas de données sur les retours, donc une partie des clients mécontents nous échappe.
- Le lien entre délai et note est une corrélation, ce n'est pas une preuve de cause à effet.
- São Paulo pèse tellement lourd qu'il peut cacher ce qui se passe dans les autres États.
- Les montants ne sont pas corrigés de l'inflation.

## Licence

Les données appartiennent à Olist et sont utilisées à des fins pédagogiques (licence CC BY-NC-SA 4.0). Le code est sous licence MIT.

Auteur : Aymen Khlifi ([AkhyRider](https://github.com/AkhyRider)).
