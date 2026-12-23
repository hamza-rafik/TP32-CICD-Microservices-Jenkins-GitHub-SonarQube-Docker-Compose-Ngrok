# TP 32 : Mise en place d’un pipeline CI/CD microservices avec Jenkins, GitHub, SonarQube, Docker Compose et Ngrok

Projet original : https://github.com/lachgar/jenkins2.git.

Le pipeline Windows suit les étapes du TP : clonage, construction des quatre services en parallèle, analyses SonarQube de `car` et `client`, puis déploiement Docker Compose. Les captures réelles et résultats finaux seront ajoutés après validation de l'exécution complète.

Les Dockerfiles d'origine et le Compose initial sont conservés dans `docs/upstream/`. Les adaptations de configuration nécessaires au démarrage seront détaillées dans le compte rendu final. Les mots de passe et tokens sont stockés localement et dans Jenkins Credentials, hors du dépôt.

Le QCM est réservé à l'étudiant : aucune réponse n'est fournie ou soumise.

Validation du webhook : ce commit modifie le README conformément à l'étape 7.5 du TP.
