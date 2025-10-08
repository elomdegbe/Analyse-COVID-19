<section id="rstudio-sir">

  ### [Analyse de la propagation du coronavirus avec le modèle SIR](https://matthiasdegbe.shinyapps.io/shinyapp_groupe_8_gee/)
<h2></h2>
  <h3>Objectif du projet</h3>

  <p>
    Développer, sous <strong>RStudio</strong>, une application interactive permettant de simuler et visualiser 
    la propagation du COVID-19 à partir du modèle épidémiologique <strong>SIR (Susceptible – Infected – Recovered)</strong>. 
    L’objectif principal était d’analyser l’impact des paramètres épidémiologiques 
    (<em>taux de transmission</em>, <em>taux de guérison</em>) sur la dynamique de l’épidémie, 
    et d’en extraire des indicateurs clés pour la prise de décision sanitaire.
  </p>

  <h3>Démarche</h3>
  <ul>
    <li><strong>Modélisation mathématique :</strong> implémentation du système d’équations différentielles du modèle SIR.</li>
    <li><strong>Simulation de scénarios :</strong> variation des paramètres (<em>β</em>, <em>γ</em>, population initiale) pour observer leur effet sur la courbe d’infection.</li>
    <li><strong>Analyse de données :</strong> calcul des taux de reproduction, pics d’infection et durée de l’épidémie selon différents contextes.</li>
    <li><strong>Visualisation interactive :</strong> conception d’une interface <strong>Shiny</strong> permettant à l’utilisateur d’ajuster les paramètres en temps réel 
      et d’observer les résultats sous forme de graphiques dynamiques.</li>
  </ul>

  <h3>Résultats</h3>
  <ul>
    <li>Application web fonctionnelle permettant de visualiser la propagation du virus selon différents scénarios de contagion.</li>
    <li>Mise en évidence du rôle critique du taux de transmission (<em>β</em>) dans la maîtrise de la pandémie.</li>
    <li>Outil pédagogique et analytique pour comprendre la dynamique des modèles épidémiologiques.</li>
  </ul>

  <h3>Compétences mobilisées</h3>
  <ul>
    <li>Data Analysis</li>
    <li>Statistical Modeling</li>
    <li>R Programming</li>
    <li>Data Visualization</li>
    <li>Web App Development (Shiny)</li>
  </ul>

  <h3>Langages et outils utilisés</h3>
  <ul>
    <li><strong>Languages :</strong> R (<em>tidyverse</em>, <em>deSolve</em>, <em>shiny</em>)</li>
    <li><strong>Utilities :</strong> RStudio, Shiny, ggplot2</li>
  </ul>

  <h3>Environnements utilisés</h3>
  <ul>
    <li>RStudio Desktop</li>
    <li>Application web hébergée sur <strong>ShinyApps.io</strong></li>
  </ul>

  <h3>Lien du projet</h3>
  <p>
  
### [Accéder à l’application en ligne](https://matthiasdegbe.shinyapps.io/shinyapp_groupe_8_gee/)
  </p>

  <p align="center">
Diagramme du modèle : <br/>
<img src="https://github.com/elomdegbe/Analyse-COVID-19/blob/main/diagramme%20modele%20sir.png" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
équations différentielles : <br/>
<img src="https://github.com/elomdegbe/Analyse-COVID-19/blob/main/equation%20diff.png" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />

<p align="center">
Résultat : <br/>
<img src="https://github.com/elomdegbe/Analyse-COVID-19/blob/main/courbe%20compartiments.png" height="50%" width="50%" alt="Disk Sanitization Steps"/>
<br />
  
</section>
