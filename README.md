### RADAR
[Demo](https://www.raodson-jeremy.com/Projets/projet_python/index.html)

Radar est un projet Python permettant de traiter un jeu de données volumineux issu de l'open data français (environ 9,6 millions de lignes) afin de générer automatiquement une interface web statique paginée et responsive permettant de consulter les résultats.

## Fonctionnalités

* **Traitement de données volumineuses :** Lecture et exploitation du fichier CSV des vitesses pratiquées par les voitures-radars en 2024.
* **Génération automatique de pages HTML :** Création dynamique d'une page d'accueil (`index.html`), de pages de résultats paginées selon les limitations de vitesse et d'une page de mentions légales.
* **Interface responsive :** Mise en page adaptée aux différentes tailles d'écrans grâce à des feuilles de style dédiées pour chaque section du site.

## Structure du projet

```text
Radar/
├── css/
│   ├── index.css             # Feuille de style de la page d'accueil
│   ├── mentions_legales.css  # Feuille de style de la page des mentions légales
│   └── radar.css             # Feuille de style des pages de résultats radar
├── data/
│   └── data.csv              # Jeu de données source (ignoré par Git car volumineux ~536 Mo)
├── img/
│   ├── 70.webp               # Visuel limitation 70 km/h
│   ├── 80.webp               # Visuel limitation 80 km/h
│   ├── 90.webp               # Visuel limitation 90 km/h
│   ├── 110.webp              # Visuel limitation 110 km/h
│   └── 130.webp              # Visuel limitation 130 km/h
├── pages/                    # Pages HTML paginées générées par le script
├── main.py                   # Script principal de lecture du CSV et de génération HTML
├── test.py                   # Script de test et d'expérimentation
├── test2.py                  # Second script de test
├── index.html                # Page d'accueil crée manuellement
├── mentions-legales.html     # Page d'informations et de sources des données
├── .gitignore                # Exclusion des fichiers volumineux (data/data.csv) et temporaires
└── README.md                 # Documentation du projet
```

## Source des données

Les données utilisées proviennent de la plateforme ouverte des données publiques françaises [**data.gouv.fr**](https://www.data.gouv.fr/datasets/jeux-de-donnees-des-vitesses-relevees-par-les-voitures-radars-a-conduite-externalisee) (*Jeu de données : Vitesses pratiquées par les voitures-radars — 2024*, publié par le ministère de l'Intérieur sous Licence Ouverte).

> **Note :** En raison de sa taille (~536 Mo), le fichier `data/data.csv` n'est pas hébergé sur ce dépôt GitHub. Il doit être téléchargé depuis `data.gouv.fr` et placé manuellement dans le dossier `data/` sous le nom `data.csv` avant d'exécuter le script.

## Installation et exécution

1. **Cloner le dépôt :**
   ```bash
   git clone <url-de-ton-depot>
   cd Radar
   ```

2. **Ajouter le fichier de données :**
   * Téléchargez le fichier CSV sur `data.gouv.fr`.
   * Placez-le dans le répertoire `data/` et renomme-le en `data.csv` (`data/data.csv`).

3. **Lancer le script Python :**
   ```bash
   python main.py
   ```

4. **Consulter le résultat :**
   Ouvrir une page générée via le dossier pages.

## Méthodologie et utilisation de l'IA

Dans le cadre du développement de **Radar**, **l'intelligence artificielle (Gemini) a été utilisée comme assistant de code et outil d'accompagnement pédagogique** :

* Aide au débogage (gestion des chemins de fichiers, logique de pagination et conditions HTML/CSS).
* Conseils sur les bonnes pratiques de développement (structure CSS responsive)
* Accompagnement sur la gestion de version avec Git (résolution de conflits, gestion du `.gitignore` pour les fichiers volumineux).

L'architecture globale, l'implémentation du script et les choix techniques ont été réalisés et validés par l'auteur du projet(MOI🫡).

## Inspiration

Ce projet s'inspire du projet python [**SAE_Python**](https://github.com/jeremyedu2005/SAE_python) mais avec une logique plus longue,structurée et compréhensible.
