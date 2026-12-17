# PHANTOM

Simulateur de ma minifusée PHANTOM, sur une seule page web.

On décrit la fusée (corps, ogive, ailerons, masse, moteur, parachute) et la page :

- trace son plan avec le centre de gravité (CG) et le centre de poussée (CP) ;
- calcule sa stabilité avec la méthode de Barrowman (coefficient de portance, marge statique) ;
- simule le vol en 2D (poussée réelle du moteur, poids qui diminue, traînée, densité de l'air selon l'altitude, ouverture du parachute) par intégration de Runge-Kutta d'ordre 4 ;
- vérifie les 8 critères du cahier des charges minifusée de Planète Sciences : finesse, Cnα, marge statique, produit marge × Cnα, vitesse en sortie de rampe, vitesse de descente, ouverture du parachute autour de l'apogée, portée balistique.

Les valeurs affichées par défaut sont un exemple, en attendant les vraies mesures de PHANTOM.

## Limites

Pas de vent, Cx constant, parachute qui s'ouvre instantanément, moteur placé tout en bas de la fusée. C'est un outil d'apprentissage : il ne remplace ni le logiciel Stabtraj ni le contrôle officiel avant un lancement.

## Sources

- [Cahier des charges minifusées](https://www.planete-sciences.org/espace/IMG/pdf/cahier_des_charges_minif_pro2x.pdf), Planète Sciences et CNES
- [Fiche du propulseur Pandora (Pro24-6G)](https://www.planete-sciences.org/espace/IMG/pdf/caracteristique_propulseur_minifusee_dans_le_cadre_du_c.pdf), Planète Sciences
- [Base des propulseurs SPOCK](https://www.planete-sciences.org/espace/spock/propulseurs.html?id=20), Planète Sciences
- J. S. Barrowman et J. A. Barrowman, *The Theoretical Prediction of the Center of Pressure*, 1966
