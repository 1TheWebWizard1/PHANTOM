# PHANTOM

Simulateur de ma minifusée PHANTOM, sur une seule page web.

*A web simulator for my model rocket PHANTOM (in French): Barrowman stability, 2D flight simulation (Runge-Kutta 4) and the 8 safety criteria of Planète Sciences.*

**Essayer le simulateur : https://1thewebwizard1.github.io/PHANTOM/**

[![Plan de la minifusée PHANTOM avec son centre de gravité, son centre de poussée et sa marge statique](preview.png)](https://1thewebwizard1.github.io/PHANTOM/)

On décrit la fusée (corps, ogive, ailerons, masse, moteur, parachute) et la page :

- trace son plan avec le centre de gravité (CG) et le centre de poussée (CP) ;
- calcule sa stabilité avec la méthode de Barrowman (coefficient de portance, marge statique) ;
- simule le vol en 2D (poussée réelle du moteur, poids qui diminue, traînée, densité de l'air selon l'altitude, ouverture du parachute) par intégration de Runge-Kutta d'ordre 4 ;
- vérifie les 8 critères du cahier des charges minifusée de Planète Sciences : finesse, Cnα, marge statique, produit marge × Cnα, vitesse en sortie de rampe, vitesse de descente, ouverture du parachute autour de l'apogée, portée balistique.

Les valeurs affichées par défaut sont un exemple, en attendant les vraies mesures de PHANTOM. Les réglages sont gardés dans le navigateur d'une visite à l'autre, et les données du vol peuvent être copiées au format CSV pour un tableur.

## Limites

Pas de vent, Cx constant, parachute qui s'ouvre instantanément, moteur placé tout en bas de la fusée. C'est un outil d'apprentissage : il ne remplace ni le logiciel Stabtraj ni le contrôle officiel avant un lancement.

## Sources

- [Cahier des charges minifusées](https://www.planete-sciences.org/espace/IMG/pdf/cahier_des_charges_minif_pro2x.pdf), Planète Sciences et CNES
- [Fiche du propulseur Pandora (Pro24-6G)](https://www.planete-sciences.org/espace/IMG/pdf/caracteristique_propulseur_minifusee_dans_le_cadre_du_c.pdf), Planète Sciences
- [Base des propulseurs SPOCK](https://www.planete-sciences.org/espace/spock/propulseurs.html?id=20), Planète Sciences
- J. S. Barrowman et J. A. Barrowman, *The Theoretical Prediction of the Center of Pressure*, 1966

## Technique

Une seule page HTML, sans bibliothèque : les calculs et les graphiques sont écrits en JavaScript natif, le plan et les courbes en SVG. Seules les polices (Barlow et Barlow Condensed) sont chargées depuis Google Fonts.

## Autrice

Christina Allam, étudiante à l'Université Claude Bernard Lyon 1. Le code a été écrit avec l'aide d'un assistant IA (Claude).
