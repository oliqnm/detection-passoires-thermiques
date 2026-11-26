# Détection des passoires thermiques à Paris

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oliqnm/detection-passoires-thermiques/blob/main/passoires_thermiques.ipynb)

Projet de machine learning (classification) réalisé dans le cadre de mon Master 2 Data Management & IA : un outil d'aide à la décision qui permet à un gestionnaire de parc locatif de **prioriser les diagnostics de performance énergétique (DPE)** en repérant les appartements parisiens susceptibles d'être classés F ou G (« passoires thermiques »).

## Résultats

Sur 5 342 appartements réservés au test final (jamais utilisés pour choisir le modèle) :

| Mesure | Résultat |
|---|---|
| Rappel : passoires détectées | **71,1 %** (824 sur 1 159) |
| Précision : alertes justes | **39,2 %** |
| Référence « tout est non-passoire » | rappel de 0 % |

Le modèle retenu est une régression logistique sur 10 variables, avec un seuil de décision de 25 % choisi par validation croisée pour privilégier la détection des passoires.

## Données

- Échantillon de 30 000 DPE réalisés à Paris en 2026, publiés par l'ADEME (21 colonnes).
- Après suppression de 2 166 lignes redondantes et sélection des appartements : **26 710 logements**, dont 21,7 % de passoires.
- Source et licence : jeu de données ADEME en open data, à retrouver sur data.ademe.fr. Le fichier `dpe_paris_2026.csv` n'est pas inclus dans ce dépôt.

## Méthode

1. **Inspection et qualité des données** : valeurs manquantes, hauteur sous plafond aberrante (280 m), incohérences entre année et période de construction.
2. **Nettoyage** : traitement des doublons (en excluant l'identifiant), périmètre limité aux appartements.
3. **Cible** : `passoire` = 1 pour les étiquettes F et G, 0 pour A à E.
4. **Prévention des fuites de données** : seules les 10 variables connues avant le diagnostic sont utilisées (consommation, émissions de CO₂ et étiquette GES exclues).
5. **Séparation 80/20 stratifiée** avant tout apprentissage.
6. **Modèle de référence** pour mesurer l'apport réel du modèle.
7. **Pipeline scikit-learn** : correction des valeurs aberrantes, imputation, encodage, normalisation, régression logistique.
8. **Comparaison de 8 versions** par validation croisée à 5 plis, puis réglage du seuil de décision.
9. **Interprétation et analyse des erreurs** : coefficients, rappel par période de construction.
10. **Livrable** : modèle sauvegardé (`joblib`) et note de conclusion destinée à la direction.

## Limites

- Le modèle ne connaît que 10 informations générales sur chaque logement et a été entraîné sur des DPE parisiens de 2026.
- Il détecte bien les passoires construites avant 1948 (environ 76 %), beaucoup moins celles de 1948 à 1974 (environ 39 %).
- Il génère de nombreuses fausses alertes (1 279 sur le jeu de test) ; le seuil doit être ajusté selon le budget disponible pour les diagnostics.
- Ses probabilités sont des estimations : il aide à prioriser, il ne remplace pas un DPE officiel.

## Lancer le projet

1. Clique sur le bouton « Ouvrir dans Colab » ci-dessus.
2. Télécharge le jeu de données ADEME et dépose `dpe_paris_2026.csv` dans l'espace de fichiers de Colab (dossier `/content`).
3. Exécute les cellules dans l'ordre.

En local : `pip install -r requirements.txt`, puis adapte le chemin du fichier CSV dans la deuxième cellule.

## Outils

Python · pandas · scikit-learn (Pipeline, ColumnTransformer, régression logistique, validation croisée) · matplotlib · joblib

## Auteure

Olivia Quenum : [GitHub](https://github.com/oliqnm)
