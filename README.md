# Regroupement automatique de textes avec Python et K-Means

## Présentation

Ce projet explore le regroupement automatique de documents textuels à l'aide de techniques de traitement automatique du langage naturel (NLP).

L'expérience utilise le dataset BBC News, composé de 2 225 articles répartis en cinq catégories :
- Business
- Entertainment
- Politics
- Sport
- Tech

L'objectif est de déterminer si des documents peuvent être regroupés automatiquement selon leurs similarités textuelles, sans utiliser leurs catégories pour entraîner le modèle.

## Technologies utilisées

- Python
- Pandas et NumPy
- Scikit-learn
- Matplotlib et Seaborn
- TF-IDF
- K-Means

## Méthodologie

1. Chargement et exploration des documents.
2. Transformation des textes en vecteurs numériques avec TF-IDF.
3. Regroupement automatique avec K-Means.
4. Comparaison des groupes obtenus avec les catégories réelles.
5. Analyse des mots caractéristiques et des erreurs de regroupement.
6. Test d'une modification du vocabulaire TF-IDF et comparaison des résultats.

Les catégories réelles sont utilisées uniquement pour évaluer et analyser les regroupements, et non pour entraîner K-Means.

## Résultats

Le premier modèle a obtenu :
- ARI : 0,5986
- NMI : 0,6869

Quatre catégories ont été relativement bien séparées. Une confusion importante subsiste entre Business et Politics.

Une seconde expérience a consisté à exclure trois termes très fréquents : `said`, `year` et `new`.

Résultats après modification :
- ARI : 0,5991
- NMI : 0,6866

Cette modification n'a pas produit d'amélioration significative.

## Conclusion

Le projet montre qu'un regroupement lexical peut identifier des ensembles de documents relativement cohérents, mais qu'il rencontre des difficultés lorsque plusieurs catégories partagent un vocabulaire similaire.

L'analyse des erreurs a permis d'identifier les limites de TF-IDF et de K-Means, et de tester expérimentalement une première piste d'amélioration.

## Structure du projet

```text
text-clustering/
├── data/
│   └── raw/
│       └── data.csv
├── notebooks/
│   └── text_clustering.ipynb
├── README.md
└── requirements.txt
```

## Exécution

1. Installer les dépendances :

```bash
pip install -r requirements.txt
```

2. Ouvrir le notebook dans Jupyter.
3. Exécuter les cellules dans l'ordre.

## Limites

Ce démonstrateur utilise des articles journalistiques en anglais. Les résultats ne peuvent pas être directement généralisés sur d'autres types de documents, qui présentent des caractéristiques différentes : textes courts, langage informel, fautes d'orthographe et diversité linguistique.
D'autres approches de prétraitement peuvent être utilisés pour améliorer les résultats pour d'autres types de documents en fonction de leur particularités.

## Remarques

Le dataset utilisé vient de la publication de D. Greene and P. Cunningham. : "Practical Solutions to the Problem of Diagonal Dominance in Kernel Document Clustering", Proc. ICML 2006.

Tous les droits, y compris les droits d'auteur, dans le contenu des articles originaux sont détenus par la BBC.

Contact Derek Greene <derek.greene@ucd.ie> pour plus d'informations.
http://mlg.ucd.ie/datasets/bbc.html

