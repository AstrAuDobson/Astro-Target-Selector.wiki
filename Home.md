# Préparation

Tout d'abord, téléchargez et installer le logiciel sur votre ordinateur.

Dans le menu "Fichier", vous trouverez deux sous-menus qui vous permettrons de mettre à jour les bases de données "Capteurs" et "Objets Célestes", il est conseillé de lancer régulièrement ces sous-menus afin de disposer des mises à jours.<br><br>


Dans le menu "Outils/Paramètres de l'observation", vous pouvez définir vos paramètres personnels:<br>
![](https://github.com/AstrAuDobson/Astro-Target-Selector/blob/main/images/ATS_menu_outils.png)

- votre Latitude/Longitude<br>
- votre imageur (s'il n'est pas présent dans la liste, il est possible de définir une largeur en px).<br>
- si votre lieu d'observation est partiel, il vous sera possible d'exclure des secteurs et même une altitude minimum.<br>
- le bougé max est la qualité souhaitée, il est conseillé de laissé sur 1 pixel.<br>
- sauf si vous utilisez des paramètres très spécifiques, les valeurs pour carte du ciel et stellarium ne doivent pas être modifiés.<br>

<br>

**Dans Stellarium :** il est nécessaire d'autoriser les contrôle distant  (nota : Stellarium 0.22 n'est pas pris en charge à ce jour).<br>
![](https://github.com/AstrAuDobson/Astro-Target-Selector/blob/main/images/ATS_config_stellarium.png)
_Configuration Générale/Commande à distance - Charger au démarrage_ <br>

<br>

**Dans Carte de Ciel :**  vérifier que le serveur est actif<br>

![](https://github.com/AstrAuDobson/Astro-Target-Selector/blob/main/images/ATS_config_cdc.png)

_Configuration/Général/Serveur_<br><br>



# Utilisation
Vous pouvez maintenant définir la date et l'heure de départ de la séance photos. <br>

![](https://github.com/AstrAuDobson/Astro-Target-Selector/blob/main/images/ATS_def_date_heure.png)

Cliquer ensuite sur le bouton de rafraîchissement. De nombreuses possibilités vous sont offertes pour affiner votre recherche : nom de l'objet, type, ranking, magintude maximum. Par défaut les objets sont triés par Ranking.<br>


En sélectionnant un objet, un graph présentant l'évolution du temps de pose sur les 2 prochaines heures apparait ainsi que des détails sur l'objet.<br>

![](https://github.com/AstrAuDobson/Astro-Target-Selector/blob/main/images/ATS_graph_horaire.png)

En partie basse de l'écran vous pourrez modifier l'intervalle de temps ainsi que la période de temps sur laquelle vous est proposé l'évolution du temps de pose. <br>
A gauche, vous avez la possibilité d'afficher l'objet dans Carte du Ciel ou Stellarium.<br>
Vous constater que le temps de pose monte assez haut, il est à noter que ces valeurs sont issues de formules théoriques, à partir d'une durée X dépendant de votre monture, celle-ci ne sera plus en mesure d'assurer un suivi sidéral suffisamment bon pour ne pas générer de défaut sur vos photos. Un réglage parfait de votre monture est aussi un impératif. <br><br>



# Préparer en amont vos soirées Astro

ATS dispose dans le menu visualisation plusieurs possibilité d'étudier le temps de pose des objets célestes en plus d'une visualisation horaire. Vous allez pouvoir connaître l'évolution sur une nuit, sur un mois et sur une année.<br>

![](https://github.com/AstrAuDobson/Astro-Target-Selector/blob/main/images/ATS_graph_annuel.png)

Dans cet exemple, nous voyons qu'il sera plus favorable de shooter M33 de juillet à septembre que de janvier à mai. Ceci vous permettra de faire une planification sur l'ensemble de l'année.<br><br>



# Pour aller plus loin

Vous souhaitez savoir comment est construit l'algo d'ATS, voici la vidéo que nous avons fait pour présenter le travail qui marque le début de l'aventure ATS.

https://youtu.be/H4C7xSLKg54





