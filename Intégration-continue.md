<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Intégration Continue (CI/CD)</h1>
<ul>
<li>
<p><strong>Outil principal</strong> : GitHub Actions</p>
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
<p>Déploiement conditionnel (Heroku ou autre)</p>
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

