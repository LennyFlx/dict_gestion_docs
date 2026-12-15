
<div align="center">

<img src="docs/assets/images/logo-fond.svg" alt="DICT Gestion" width="180">

# DICT Gestion — Documentation

**La documentation officielle du plugin DICT Gestion pour QGIS.**

![QGIS](https://img.shields.io/badge/QGIS-Plugin-589632?logo=qgis&logoColor=white)
![Zensical](https://img.shields.io/badge/Documentation-Zensical-526CFE)
![GitHub Pages](https://img.shields.io/badge/Hébergement-GitHub%20Pages-222222?logo=github&logoColor=white)
![Documentation](https://github.com/LennyFlx/dict_gestion_docs/actions/workflows/docs.yml/badge.svg)

### [Consulter la documentation officielle](https://lennyflx.github.io/dict_gestion_docs/)

</div>

---

## À propos

DICT Gestion est un plugin QGIS développé par la **Régie des Eaux DLVAgglo**, destiné à simplifier le traitement des déclarations DT/DICT par les exploitants de réseaux.

Ce dépôt regroupe l'ensemble des sources de sa documentation utilisateur, indépendamment du code source du plugin.

La documentation a pour objectif d'accompagner les utilisateurs dans la prise en main du plugin, sa configuration et son utilisation au quotidien.

## Contenu de la documentation

- **Prise en main** — Présentation, installation et configuration du plugin.
- **Guide utilisateur** — Traitement des déclarations, génération des plans et finalisation des réponses.
- **Fonctionnalités complémentaires** — Sauvegarde des déclarations, envoi par email et fonctionnalités avancées.
- **Comprendre le plugin** — Explications des mécanismes et des traitements automatiques.
- **Ressources** — Gabarits de mise en page et projet QGIS téléchargeables.
- **Assistance** — Résolution des problèmes courants.

## Technologies utilisées

La documentation est construite à l'aide des technologies suivantes :

| Technologie | Utilisation |
|---|---|
| Markdown | Rédaction des contenus |
| Zensical | Génération du site de documentation |
| CSS | Personnalisation de l'interface |
| GitHub Actions | Construction et publication automatisées |
| GitHub Pages | Hébergement de la documentation |

## Développement local

### Récupérer le projet

```bash
git clone https://github.com/LennyFlx/dict_gestion_docs.git
cd dict_gestion_docs
```

### Créer un environnement virtuel

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Installer les dépendances

```bash
pip install -r requirements.txt
```

### Prévisualiser la documentation

```bash
zensical serve
```

La documentation est alors accessible localement à l'adresse :

http://localhost:8000

### Construire le site

```bash
zensical build --clean
```

Les fichiers générés sont disponibles dans le dossier `site/`.

## Structure du projet

```text
dict_gestion_docs/
├── .github/
│   └── workflows/
│       └── docs.yml
├── docs/
│   ├── assets/
│   │   ├── downloads/
│   │   └── images/
│   ├── stylesheets/
│   ├── index.md
│   └── ...
├── .gitignore
├── README.md
├── requirements.txt
└── zensical.toml
```

## Publication

La documentation est automatiquement construite et publiée sur GitHub Pages à chaque modification envoyée sur la branche `main`.

Le processus de publication est entièrement automatisé grâce à GitHub Actions.

Aucune intervention manuelle n'est nécessaire pour mettre à jour le site en ligne.

## Contributions

La documentation est amenée à évoluer au fil des mises à jour de DICT Gestion et des retours de ses utilisateurs.

Les suggestions d'amélioration, corrections et signalements d'erreurs sont les bienvenus.

Vous pouvez ouvrir une [issue](https://github.com/LennyFlx/dict_gestion_docs/issues) sur ce dépôt pour transmettre vos retours concernant la documentation.

---

<div align="center">

**DICT Gestion**

Développé par la Régie des Eaux DLVAgglo.  
  
<img src="docs/assets/images/logo-regie-dlva.png" alt="Régie des Eaux de DLVAgglo" width="220">

[Documentation officielle](https://lennyflx.github.io/dict_gestion_docs/)

</div>
