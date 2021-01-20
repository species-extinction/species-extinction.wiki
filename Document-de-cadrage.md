# Problème Abordé

Nous avons pour but de visualiser l’impact des êtres humains sur l’extinction des espèces animales. Nous voudrions répondre aux questions :
- Quelles sont les pratiques humaines ayant eu une grande influence sur l'extinction des espèces animales ?
- Quelles sont les régions où le nombre d'espèces disparues est le plus important ?
- Quelles catégories animales sont les plus touchées par l'extinction ?

# A qui s’adresse notre visualisation ? Quelles tâches à effectuer ?

Notre visualisation peut s’adresser à n’importe quelle personne s’intéressant aux causes de l’extinction des espèces. Elle a pour but de sensibiliser les personnes aux pratiques humaines néfastes sur la faune ainsi que d’apporter des connaissances générales à propos des espèces disparues. Cette visualisation peut aussi servir de point d’appui aux organismes défenseurs de causes animales. <br>
Pour se faire, nous avons plusieurs tâches à réaliser : 
- Une carte interactive, indiquant le nombre d'espèces disparues par pays/régions du monde. 
- Ouverture de pop-up lorsqu'un clic est effectué sur une région, contenant des graphes donnant d'autres informations comme le type d'habitat des espèces le plus atteint par l'extinction dans cette région, et/ou encore la cause d'extinction la plus répandue dans cette région.
- Ajout d’un slider de temps permettant de visualiser les extinctions aux cours des années/décennies

# Sources de données

[Lien vers les donnees](https://www.endangeredspeciesinternational.org/extinct_list.htm)

Intérêt: très complète sur le 20ème siècle et possède des infos sur le taxonomie(classe, ordre, famille, etc.) des espèces, la cause de la disparition, type d'environnement (aquatique, terrestre) et même des détails assez précis sur l’habitat (eaux profondes, forêt tropicales, forêt de châtaigniers).

Limite: pas très à jour donc convient mieux pour comprendre l'évolution de l’extinction des espèces au cours du dernier siècle que pour avoir un visuel actuel et permettant de prendre des décisions.


[Lien vers l’API de IUCN](http://apiv3.iucnredlist.org/api/v3/docs#general) qui nous permettra si on a le temps de compléter nos données ou de réaliser d’autres graph.

# Travaux importants liés au projet

[Une map interactive pour montrer des espèces en extinction](https://www.theguardian.com/environment/interactive/2012/sep/03/extinct-and-endangered-species-interactive)

Ce projet nous fait visualiser le nombre d’espèces en extinction de chaque pays et il utilise une base de données similaire à la nôtre (IUCL Red List). Par contre, la map a été réalisée avec Adobe Flash donc nous devons en créer une similaire avec d3.

[TP 3: Données spatiales avec D3.js](https://codesandbox.io/s/covid-19-france-mars-avril-iro5x?file=/index.html:1255-1282)

Durant ce tp nous avons fait une visualisation du nombre d’hospitalisation par jour pour chaque région. Dans la partie bonus nous avons fait un slider de temps pour visualiser l’évolution de l’hospitalisation. Nous voudrions faire pareil pour montrer l’évolution du nombre d’extinction par pays/régions au fil du temps.

[IUCN](https://www.iucnredlist.org/search/stats)

Le site de IUCN propose des visualisations des données selon notre filtre de recherche. Parmi les espèces filtrées, nous pouvons voir le pourcentage de chaque type d’animal dans un graphe en camembert, de différentes menaces principales en histogramme, etc. Nous aimerions nous inspirer de ces graphes pour montrer le type d’habitats et des causes principales des espèces en extinction des pays/régions dans un popup.


# Organisation

* Nous avons créé un serveur Discord que nous utilisons pour communiquer.
* Deux réunions par semaine (lundi & vendredi) pour faire le point sur les tâches effectuées, celles en cours et celles à faire pour la prochaine réunion.
* Rôles:
    * Design: tout le monde
    * D3
       * map: Anthony Scriven
       * pop-up: Yilei Pan, Aristide Dullin
    * Preprocessing: Thomas BLAIN
