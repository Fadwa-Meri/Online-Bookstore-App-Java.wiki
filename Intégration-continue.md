<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Intégration Continue (CI/CD)</h1>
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
