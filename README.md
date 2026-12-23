# TP 32 : Mise en place d’un pipeline CI/CD microservices avec Jenkins, GitHub, SonarQube, Docker Compose et Ngrok

Ce TP met en place la chaîne **GitHub → Ngrok → Jenkins → builds Maven et analyses SonarQube → Docker Compose** pour les services `car`, `client`, `gateway` et `server_eureka`.

Sujet suivi : [TP 32 sur MLIAEdu](https://mliaedu.toubkalit.com/student/courses/7/labs/292).

Le point de départ est le [dépôt fourni dans le TP](https://github.com/lachgar/jenkins2.git). Le code métier est repris de ce projet. Les corrections nécessaires pour exécuter le sujet sur cette machine Windows sont détaillées plus bas ; les Dockerfiles et le Compose de départ sont conservés dans [docs/upstream](docs/upstream).

## Résultats obtenus

| Vérification | Résultat réellement observé |
| --- | --- |
| Build manuel Jenkins | **SUCCESS**, exécution **#6** |
| Build automatique après push | **SUCCESS**, exécution **#7**, cause GitHub push |
| Maven | Les quatre services sont compilés et empaquetés |
| SonarQube | Analyses de `car` et `client` traitées avec succès |
| Docker Compose | Sept conteneurs du déploiement microservices démarrés |
| Vérifications HTTP | Client, Car et routage Gateway vérifiés avec **HTTP 200** |
| Eureka | `GATEWAY`, `SERVICE-CLIENT` et `SERVICE-CAR` enregistrés **UP** |
| GitHub webhook | Événement `push` livré avec **HTTP 200** |

Les commandes Maven du sujet utilisent **`-DskipTests`** : les tests sont compilés mais ne sont pas exécutés. Les contrôles HTTP ci-dessous vérifient séparément le fonctionnement réel des services déployés.

**Le QCM est laissé à l’étudiant : aucune réponse n’a été fournie ou soumise.**

## 1. Projet, Jenkins et outils

Le dépôt contient les quatre modules Maven et le répertoire `deploy/`. Jenkins s’exécute localement sous Windows sur le port 8080. L’installation existante du TP précédent est réutilisée, avec son authentification et son accès à Docker Desktop.

L’outil Maven est nommé **`maven`**, conformément au pipeline. Java 17 sert à compiler les applications. Le plugin **SonarQube Scanner for Jenkins** est installé ; l’outil **SonarScanner** est déclaré avec installation automatique. Comme dans le script du TP, les analyses utilisent effectivement le scanner **Maven**.

Les deux intégrations Jenkins portent les noms exacts **`SonarQube-Car`** et **`SonarQube-Client`**, avec l’URL locale `http://localhost:9999`. Leurs tokens sont conservés dans Jenkins Credentials sous les identifiants `tp32-sonar-car` et `tp32-sonar-client`. Le fichier d’environnement privé de Compose utilise la credential de type fichier `tp32-deploy-env`.

## 2. Exécution du pipeline Jenkins

Le [Jenkinsfile](Jenkinsfile) reprend le déroulement du sujet :

1. **Cloner le dépôt** sur la branche `main`.
2. Construire les quatre services **en parallèle**.
3. Dans les branches Car et Client, enchaîner le build avec `mvn clean verify sonar:sonar` et leur configuration SonarQube respective.
4. Exécuter **Docker Compose** dans `deploy/` avec `up -d --build`.

![Pipeline Jenkins exécuté](docs/images/pipeline-manuel.png)

**Figure 1 — Vue réelle des étapes : build manuel #6 et build automatique #7.** Les builds parallèles, les deux analyses SonarQube et le déploiement Docker Compose sont terminés avec succès. Les durées enregistrées incluent les pauses de la machine pendant le TP et ne constituent pas une mesure de performance.

![Console réelle du pipeline](docs/images/pipeline-console-success.png)

**Figure 2 — Fin de la console Jenkins.** La sortie montre l’exécution de Docker Compose et la conclusion `Finished: SUCCESS`. Il s’agit d’une capture d’exécution, pas d’une capture du code du pipeline.

Le [journal complet du build manuel](docs/logs/pipeline-manual.txt) et [les états de ses étapes](docs/logs/pipeline-manual-stages.json) permettent de consulter les commandes et leurs résultats.

## 3. SonarQube et PostgreSQL

SonarQube est démarré avec [sonarqube-compose.yml](sonarqube-compose.yml) sur le port **9999**, accompagné de PostgreSQL et de volumes persistants. La limite `vm.max_map_count` requise par Elasticsearch a été configurée dans l’hôte Docker.

Les projets **car** et **client** ont chacun un token d’analyse limité au projet, stocké hors de GitHub. Le scanner provisionne son Java d’exécution ; les sources restent compilées pour Java 17.

![Résultat SonarQube Car](docs/images/sonarqube-car.png)

**Figure 3 — Tableau de bord réel du projet Car.** L’analyse est disponible avec ses métriques et son état de Quality Gate.

![Résultat SonarQube Client](docs/images/sonarqube-client.png)

**Figure 4 — Tableau de bord réel du projet Client.** Le projet a également reçu une analyse récente depuis Jenkins.

| Mesure SonarQube | Car | Client |
| --- | ---: | ---: |
| Lignes de code | 242 | 196 |
| Bugs | 0 | 0 |
| Vulnérabilités | 0 | 1 |
| Code smells | 3 | 2 |
| Couverture | 0.0 % | 0.0 % |
| Quality Gate observée | OK | OK |

Ces résultats décrivent le code du TP : un pipeline réussi ne signifie pas qu’il n’existe aucune issue dans le projet. La couverture n’est pas alimentée puisque les tests sont désactivés dans les commandes du sujet.

Les valeurs détaillées sont conservées dans [les métriques Car](docs/logs/sonar-car-metrics.json), [les métriques Client](docs/logs/sonar-client-metrics.json), ainsi que [l’historique d’analyse Car](docs/logs/sonar-car-analyses.json) et [Client](docs/logs/sonar-client-analyses.json).

## 4. Déploiement et contrôles fonctionnels

Le déploiement conserve les composants du projet de départ : MySQL, Consul, Eureka, Gateway, Client, Car et phpMyAdmin. Le projet Compose est nommé **`tp32`** ; SonarQube et sa base sont isolés dans **`tp32-sonar`**.

![Conteneurs réellement démarrés](docs/images/docker-containers.png)

**Figure 5 — Sortie réelle de `docker ps` dans une console Jenkins de vérification.** Les conteneurs du TP sont filtrés par projet Compose pour montrer leur état et leurs ports.

![Contrôles HTTP dans la console](docs/images/http-verification.png)

**Figure 6 — Requêtes HTTP réellement exécutées après déploiement.** Les réponses de santé et les appels via Gateway sont contrôlés depuis la machine hôte.

![Registre Eureka](docs/images/eureka-registry.png)

**Figure 7 — Registre Eureka réel.** Les services Gateway, Client et Car sont visibles avec le statut `UP`.

![Clients accessibles via Gateway](docs/images/gateway-client.png)

**Figure 8 — Réponse réelle de `/SERVICE-CLIENT/api/client` via la Gateway.** Les données proviennent du service Client et de MySQL.

![Voitures accessibles via Gateway](docs/images/gateway-car.png)

**Figure 9 — Réponse réelle de `/SERVICE-CAR/api/car` via la Gateway.** La réponse HTTP 200 contient `[]` : la base Car est vide au démarrage, car le code fourni ne crée aucune voiture de démonstration. Cette réponse vérifie le routage effectif vers Car.

Voir [les réponses HTTP enregistrées](docs/logs/http-checks.json), [la liste des conteneurs](docs/logs/docker-ps.txt) et [la console de vérification](docs/logs/verification-console.txt).

| Interface | Adresse locale |
| --- | --- |
| Jenkins | `http://localhost:8080` |
| SonarQube | `http://localhost:9999` |
| Eureka | `http://localhost:8761` |
| Gateway Client | `http://localhost:8888/SERVICE-CLIENT/api/client` |
| Gateway Car | `http://localhost:8888/SERVICE-CAR/api/car` |
| Client direct | `http://localhost:8088/api/client` |
| Santé Client | `http://localhost:8088/actuator/health` |
| Car direct | `http://localhost:8089/api/car` |
| Consul | `http://localhost:8500` |
| phpMyAdmin | `http://localhost:8081` |

## 5. Ngrok, webhook et déclenchement par push

Ngrok expose le port local Jenkins 8080 au moyen d’un tunnel HTTPS. Le webhook GitHub est actif, utilise `application/json`, conserve la validation TLS et écoute l’événement **push**. Son URL se termine par **`/github-webhook/`**. Le trigger Jenkins `githubPush()` est activé.

![Tunnel ngrok actif](docs/images/ngrok-tunnel.png)

**Figure 10 — Tunnel ngrok réellement connecté au port Jenkins.** Le token d’authentification est conservé dans une configuration privée et n’apparaît pas dans cette capture.

![Réception du webhook](docs/images/ngrok-webhook.png)

**Figure 11 — Requêtes `POST /github-webhook/` ayant reçu `200 OK`.** La capture est limitée au statut des requêtes ; les données personnelles du payload ne sont pas publiées.

Une modification du README a été commitée puis poussée pour tester le déclenchement demandé dans le sujet.

![Départ du build après push](docs/images/webhook-build-start.png)

**Figure 12 — Début du build automatique #7.** Jenkins indique explicitement `Started by GitHub push by hamza-rafik`.

![Réussite du build déclenché automatiquement](docs/images/webhook-build-success.png)

**Figure 13 — Fin du même build automatique.** Les étapes se terminent avec succès, y compris les analyses et le déploiement.

Les preuves complémentaires sont [les livraisons GitHub](docs/logs/github-webhook-deliveries.json), [les métadonnées du build automatique](docs/logs/pipeline-webhook-build.json) et [sa console](docs/logs/pipeline-webhook.txt).

## Adaptations nécessaires par rapport aux fichiers de départ

| Point du sujet ou du dépôt initial | Adaptation appliquée et raison |
| --- | --- |
| URL de clonage du script d’exemple | Remplacée par ce dépôt personnel ; la source initiale reste `lachgar/jenkins2` |
| Variables SonarQube `SONARQUBE_JDBC_*` | Utilisation des variables prises en charge **`SONAR_JDBC_*`** |
| PostgreSQL avec tag mouvant `latest` | Version `17-alpine` pour conserver le montage de données du TP et une version déterminée |
| Dockerfiles avec deux builds Maven et anciens tags Java | Les JAR construits par Jenkins sont copiés dans l’image Java 17 ; fichiers originaux conservés dans `docs/upstream/` |
| `sonar:sonar` non résolu | Déclaration du plugin officiel `sonar-maven-plugin` version `5.9.0.7382` dans Car et Client |
| Cache Sonar partagé et chemins Windows longs | Caches séparés par service dans un chemin court sous `%TEMP%` ; les analyses restent parallèles |
| Ports internes Car/Client différents des mappings Compose | `SERVER_PORT` aligne les ports internes sur 8089 et 8088 |
| Configuration Eureka imbriquée sous `spring.cloud` et variable ne conservant pas `defaultZone` | Configuration JSON Spring explicite vers `eureka-server:8761`, avec enregistrement par adresse IP |
| URL Client en `localhost` dans Car | URL externalisée avec `@Value`, valeur locale d’origine conservée ; Compose utilise `gateway-service` |
| Secrets d’exemple dans `.env` | Exclusion des fichiers réels du dépôt ; exemples sans vrais secrets et injection du fichier privé par Jenkins Credentials |
| Ressources de la machine | Limites de heap Java et réglages MySQL adaptés aux 8 Go de RAM disponibles |
| Ancienne commande `docker-compose` | Utilisation du plugin installé **`docker compose`**, avec le même objectif `up -d --build` |

Les corrections concernent l’intégration et la configuration. Les entités, contrôleurs, traitements et données de démonstration du projet restent ceux du TP, hormis l’externalisation de l’URL de communication citée ci-dessus.

## Reproduire le TP

1. Installer Java 17, Maven, Docker Desktop et Jenkins ; déclarer Maven sous le nom `maven` et installer les plugins Pipeline, GitHub et SonarQube Scanner.
2. Copier `.env.example` vers `.env`, définir un mot de passe local, puis lancer `docker compose -p tp32-sonar -f sonarqube-compose.yml up -d`. Attendre que SonarQube soit opérationnel sur 9999.
3. Dans SonarQube, créer `car` et `client`, puis leurs tokens d’analyse. Dans Jenkins, configurer `SonarQube-Car` et `SonarQube-Client`, et stocker les tokens dans Credentials.
4. Préparer les valeurs de `deploy/.env.example` dans un fichier privé avec des identifiants MySQL cohérents. L’ajouter comme credential fichier Jenkins `tp32-deploy-env`.
5. Créer un job Pipeline, renseigner le projet GitHub, coller le `Jenkinsfile` et activer le trigger GitHub. Lancer un build manuel puis contrôler les analyses et les services.
6. Authentifier ngrok localement et lancer le tunnel vers 8080. Ajouter le webhook HTTPS terminé par `/github-webhook/`, de type JSON, pour l’événement push.
7. Modifier le README, faire commit et push, puis vérifier une livraison HTTP 200 et le nouveau build automatique.

Après un redémarrage, attendre l’enregistrement Eureka et le rafraîchissement de découverte de la Gateway (environ 30 à 60 secondes après le démarrage des services).

Les services locaux Jenkins, Docker et ngrok doivent rester démarrés pendant les démonstrations. Si l’URL du tunnel change, mettre à jour le webhook. Les tokens d’analyse expirent et doivent être renouvelés localement lorsqu’ils arrivent à échéance.
