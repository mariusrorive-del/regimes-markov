# Régimes de marché et chaînes de Markov

Modélisation de l'effet des annonces tarifaires américaines sur les marchés financiers par une chaîne de Markov à quatre états : marché stable, incertitude, forte volatilité, stabilisation.

## Contenu

Le notebook `approche.ipynb` contient :

- la structure de la matrice de transition de référence ;
- deux façons d'intégrer les annonces : changement de matrice (chaîne contrôlée) et logit multinomial à probabilités variables ;
- le calcul de la distribution stationnaire et du temps moyen de retour au calme ;
- une comparaison chiffrée entre un régime calme et un régime de tensions tarifaires ;
- une vérification par Monte-Carlo et la simulation d'un scénario d'annonces.

Les figures produites par le notebook sont enregistrées dans `figures/`.

![Distribution stationnaire et temps de retour en fonction de l'intensité de l'annonce](figures/approche_B.png)

![Scénario d'annonces sur 120 séances](figures/scenario.png)

Les matrices et les coefficients sont fixés à la main à titre d'illustration ; ils ne sont pas estimés sur des données.

## Dépendances

Python 3, NumPy, Matplotlib, Jupyter.
