# ADR 006 · Déploiement de MaintAI

## Contexte

L'équipe doit déployer une version testée sur une machine équipée de Docker. L'image, le modèle et les données de référence doivent correspondre à la même version.

## Décision

GitHub Actions vérifie et construit l'application. Pour un tag `v*`, la CI publie l'image dans GHCR et conserve le modèle et les données de référence dans l'artefact `maintai-modele` du même run. Le PC cible reçoit `deploy/compose.yaml`, un `.env` local contenant le tag d'image et la clé API, ainsi que `models/` et `data/` extraits de l'artefact. Docker Compose démarre l'API et l'interface.

Pour une mise à jour, préparer l'image et les artefacts de la nouvelle version, renseigner `MAINTAI_IMAGE`, puis relancer Compose. Vérifier `/health`, le chargement du modèle et la version dans `/docs`. Pour un retour arrière, restaurer le tag précédent et les artefacts correspondants si ceux-ci ont changé. Relancer Compose et effectuer les mêmes vérifications.

## Conséquences

Le PC cible n'a besoin ni de Python installé sur l'hôte ni du code source. L'équipe doit conserver les images et les artefacts des versions encore utilisables, gérer le secret de déploiement et garder ensemble les versions de l'image, du modèle et des données. Le remplacement des conteneurs peut provoquer une courte interruption. Les compteurs de requêtes repartent à zéro au redémarrage.
