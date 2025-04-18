<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Automatisation des tests</h1>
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