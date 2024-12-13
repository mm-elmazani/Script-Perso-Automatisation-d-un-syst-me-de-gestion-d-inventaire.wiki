# Gestion d'Inventaire - Wiki

Bienvenue sur le wiki du projet de gestion d'inventaire. Ce projet permet de :
- Consolider des fichiers CSV d'inventaire.
- Effectuer des recherches avancées.
- Générer des rapports consolidés au format CSV.

## Contenu du Wiki
- [Fonctionnalités du Programme](https://github.com/mm-elmazani/Script-Perso-Automatisation-d-un-syst-me-de-gestion-d-inventaire/wiki/Automatisation-d%E2%80%99un-syst%C3%A8me-de-gestion-d%E2%80%99inventaire#fonctionnalit%C3%A9s-du-programme)
- [Rapport sur l'utilisation des outils d'IA](https://github.com/mm-elmazani/Script-Perso-Automatisation-d-un-syst-me-de-gestion-d-inventaire/wiki/Automatisation-d%E2%80%99un-syst%C3%A8me-de-gestion-d%E2%80%99inventaire#rapport-sur-lutilisation-des-outils-dia)
- [Vidéo de démonstration](https://github.com/mm-elmazani/Script-Perso-Automatisation-d-un-syst-me-de-gestion-d-inventaire/wiki/Automatisation-d%E2%80%99un-syst%C3%A8me-de-gestion-d%E2%80%99inventaire#vid%C3%A9o-de-d%C3%A9monstration)

# Fonctionnalités du Programme

## Consolidation des fichiers CSV
- **Spécifique** : Fusionner plusieurs fichiers CSV provenant d'un dossier en une base de données unique.
- **Mesurable** : Validation par la taille et la qualité des données consolidées.
- **Atteignable** : Implémenté avec la bibliothèque `pandas` pour une manipulation efficace des données.
- **Pertinent** : Facilite la gestion centralisée des stocks de produits.
- **Temporel** : Le processus de consolidation s'exécute en moins de 2 secondes sur des fichiers de taille moyenne (jusqu'à 1000 lignes).

## Recherche dans les données
- **Spécifique** : Permettre la recherche de produits par catégorie, plage de prix ou multicritères.
- **Mesurable** : Validation des résultats par des tests unitaires couvrant chaque critère de recherche.
- **Atteignable** : Implémenté avec des filtres dynamiques sur des DataFrames `pandas`.
- **Pertinent** : Offre une vision claire et rapide de l'inventaire.
- **Temporel** : Résultats affichés instantanément pour des bases de données jusqu'à 5000 lignes.

## Génération de rapports
- **Spécifique** : Produire des rapports CSV consolidés avec des statistiques par catégorie.
- **Mesurable** : Vérification que le fichier CSV est correctement généré et contient les statistiques attendues.
- **Atteignable** : Implémenté avec les méthodes d'agrégation de `pandas`.
- **Pertinent** : Simplifie la gestion des inventaires en résumant les données critiques.
- **Temporel** : Génération d'un rapport CSV en moins de 1 seconde.


# Rapport sur l'utilisation des outils d'IA

## Outils utilisés
### ChatGPT
- **Objectif** : Générer du code Python pour les fonctionnalités principales, proposer des corrections et des optimisations.
- **Usage** : Génération des modules `consolidation.py`, `recherche.py`, et `generation_rapport.py`, ainsi que des fichiers de test.
- **Résultats** :
  - 80% du code a été produit directement par ChatGPT.
  - Corrections apportées pour s'assurer de la conformité avec les attentes du devoir.

### GitHub Copilot
- **Objectif** : Suggestions automatiques pour compléter le code manuellement écrit.
- **Usage** : Utilisé principalement pour les ajustements et la documentation (comme le fichier README).

## Expérience
- **Ce qui a bien marché** :
  - ChatGPT a permis de générer rapidement des fonctions prêtes à l'emploi.
  - L'intégration des tests avec ChatGPT a permis de trouver des bugs avant la soumission.
- **Ce qui a moins bien marché** :
  - Certains fichiers générés par ChatGPT nécessitaient des ajustements (chemins, formats, etc.).
  - Gestion des tests unitaires plus complexe avec des permissions Windows (corrigé grâce à des suggestions).

## Conclusion
L'IA a permis de gagner un temps considérable tout en améliorant la qualité globale du code grâce aux suggestions et aux bonnes pratiques fournies.

# Vidéo de démonstration

Une courte vidéo (~2 minutes) montrant :
- La consolidation des fichiers CSV.
- Une recherche dans l'inventaire.
- La génération d'un rapport consolidé.
- l'exécution des tests unitaires 
[Regarder la vidéo ici](https://youtu.be/PwUI5zqFsjw)
