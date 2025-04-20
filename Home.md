<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Wiki du Projet Génie Logiciel – ISITD 2025 : Application de Librairie en Ligne</h1>
<h2> Description du projet</h2>
<p>Ce projet consiste à développer une application web de librairie en ligne en utilisant le framework Spring Boot, le moteur de template Thymeleaf et une base de données MySQL. L'application permet aux utilisateurs de créer un compte, consulter un catalogue de livres, effectuer des recherches, gérer un panier d’achats et passer des commandes. Une interface d’administration permet aux gestionnaires d’ajouter, modifier ou supprimer des livres.</p>
<p>Ce projet vise à :</p>
<ul>
<li>
<p>Réaliser une mise en œuvre full stack complète d’un système logiciel</p>
</li>
<li>
<p>Exploiter un projet open source existant comme base, avec personnalisation, restructuration et ajout de nouvelles fonctionnalités</p>
</li>
<li>
<p>Élaborer un cahier des charges et modéliser les besoins fonctionnels et techniques</p>
</li>
<li>
<p>Concevoir une architecture MVC modulaire et évolutive</p>
</li>
<li>
<p>Gérer le projet en méthode agile (Scrum) avec des sprints, un backlog produit, et une planification collaborative</p>
</li>
<li>
<p>Utiliser Maven pour la gestion des dépendances, le build et les tests</p>
</li>
<li>
<p>Implémenter des tests automatisés avec JUnit et des rapports de couverture (Jacoco)</p>
</li>
<li>
<p>Mettre en place un pipeline d’intégration continue avec GitHub Actions</p>
</li>
<li>
<p>Simuler des environnements de développement, test et production</p>
</li>
</ul>
<p>L’objectif pédagogique est de mettre en pratique l’ensemble du cycle de vie d’un logiciel — de la conception initiale au déploiement continu — dans des conditions proches d’un projet professionnel.</p>
<hr>
<h2> Acteurs et rôles</h2>

Acteur | Rôle
-- | --
Développeur Backend | Implémente la logique métier, les API REST et l'intégration BDD
Développeur Frontend | Développe les interfaces utilisateur avec Thymeleaf
DBA | Gère le schéma et les requêtes de la base de données MySQL
Testeur | Rédige et exécute les tests unitaires et d'intégration
Scrum Master | Coordonne le projet et organise les sprints
DevOps | Met en place la CI/CD, déploiement et automatisation


<hr>
<h2> Exigences fonctionnelles</h2>
<ul>
<li>
<p>Création de compte utilisateur et authentification sécurisée</p>
</li>
<li>
<p>Affichage du catalogue de livres par catégorie</p>
</li>
<li>
<p>Recherche de livres par titre, auteur ou mot-clé</p>
</li>
<li>
<p>Ajout d’un livre au panier, modification et suppression</p>
</li>
<li>
<p>Passage de commande et confirmation</p>
</li>
<li>
<p>Interface administrateur pour ajouter, modifier, supprimer un livre</p>
</li>
</ul>
<h2> Exigences non fonctionnelles</h2>
<ul>
<li>
<p>Interface responsive et accessible (Bootstrap)</p>
</li>
<li>
<p>Sécurité des données personnelles (hashage, session sécurisée)</p>
</li>
<li>
<p>Performance optimisée (mise en cache, pagination)</p>
</li>
<li>
<p>Code maintenable et documenté</p>
</li>
<li>
<p>Disponibilité et tolérance aux erreurs simulées</p>
</li>
</ul>
<hr>
<h2> Gestion des versions (Git)</h2>
<ul>
<li>
<p><code inline="">main</code> : branche de production stable</p>
</li>
<li>
<p><code inline="">develop</code> : branche de développement intégrant les fonctionnalités validées</p>
</li>
<li>
<p><code inline="">feature/nom-fonction</code> : développement d’une nouvelle fonctionnalité</p>
</li>
<li>
<p><code inline="">bugfix/nom-correctif</code> : correction de bugs</p>
</li>
<li>
<p><code inline="">release/1.0.0</code> : préparation d’une version de déploiement</p>
</li>
</ul>
<p>Stratégie utilisée : <strong>Git Flow</strong></p>
<hr>
<h2> Automatisation des tests</h2>
<ul>
<li>
<p><strong>Framework</strong> : JUnit</p>
</li>
<li>
<p><strong>Objectifs</strong> : tester les services, contrôleurs et la logique métier</p>
</li>
<li>
<p><strong>Couverture</strong> : générée avec Jacoco</p>
</li>
<li>
<p><strong>Commandes</strong> :</p>
<ul>
<li>
<p><code inline="">mvn clean test</code> : exécute les tests</p>
</li>
<li>
<p><code inline="">mvn jacoco:report</code> : génère la couverture</p>
</li>
</ul>
</li>
<li>
<p><strong>Localisation des rapports</strong> : <code inline="">/target/site/jacoco</code></p>
</li>
</ul>
<hr>
<h2> Intégration Continue (CI/CD)</h2>
<ul>
<li>
<p><strong>Outils utilisés</strong> : GitHub Actions et Jenkins</p>
</li>
<li>
<p><strong>Étapes automatisées</strong> :</p>
<ul>
<li>
<p>Checkout du code source</p>
</li>
<li>
<p>Installation des dépendances Maven</p>
</li>
<li>
<p>Compilation et exécution des tests</p>
</li>
<li>
<p>Génération des artefacts</p>
</li>
<li>
<p>Déploiement conditionnel (Heroku, Jenkins ou autre)</p>
</li>
</ul>
</li>
<li>
<p><strong>Pipeline Jenkins</strong> : défini à l’aide d’un <code inline="">Jenkinsfile</code> versionné dans le dépôt GitHub. Ce pipeline permet d’automatiser toutes les étapes du build, des tests jusqu’au déploiement.</p>
</li>
<li>
<p><strong>Fonctionnalités Jenkins activées</strong> :</p>
<ul>
<li>
<p>Déclenchement automatique via Webhook Git</p>
</li>
<li>
<p>Envoi de notification par email en cas d’échec</p>
</li>
<li>
<p>Affichage des étapes dans Blue Ocean (UI Jenkins)</p>
</li>
<li>
<p>Possibilité d’étendre le pipeline avec Docker ou Kubernetes (optionnel)</p>
</li>
</ul>
</li>
<li>
<p><strong>Fichier de configuration</strong> : <code inline="">.github/workflows/build.yml</code></p>
</li>
<li>
<p><strong>Notifications</strong> : via GitHub en cas d’erreur (tests, build)</p>
</li>
<li>
<p><strong>Améliorations possibles</strong> : ajout de Docker pour un déploiement standardisé</p>
</li>
</ul>
<hr>
<p>&nbsp;</p></body></html><!--EndFragment-->
</body>
</html>