# Tesla à batterie LFP : limite de charge intelligente

Pour une Tesla à batterie **LFP** (Model 3 / Y « RWD » / « Propulsion ») dont les **heures** de charge sont planifiées par le fournisseur d'énergie (ici l'appli **ENGIE**, « prête pour 15h30 »). Home Assistant ne règle que la **limite de charge**.

## La règle

- **90 % au quotidien** : largement assez pour ~20 km/jour, avec de la marge l'hiver.
- **100 % une fois par semaine** : Tesla le recommande pour les LFP, pour **recaler la jauge** (la voiture estime mal le pourcentage si elle ne monte jamais en haut). Chaque matin à 7h00, la limite passe à 100 % si :
  - la dernière charge complète date d'**au moins 7 jours** (obligatoire) ;
  - ou d'**au moins 4 jours** ET la journée est **ensoleillée** (prévision Solcast ≥ 5 kWh, et pas mieux demain) : la charge se finit alors au soleil.
- **99 % compte comme charge complète** : sur une LFP, le dernier pourcent est très lent (équilibrage des cellules) et le fournisseur coupe souvent la charge à l'heure cible avant. On a observé une voiture bloquée à 99 % pendant 1 h 20 sans jamais atteindre 100 %.
- Dès 99 %, la date est notée et la limite repasse à 90 %.

## Mode « Départ 100 % »

Un interrupteur + une date/heure de départ :
- limite à 100 % jusqu'au départ (le retour à 90 % est bloqué) ;
- le fournisseur garde la main sur les heures de charge ; HA **ne lance lui-même la charge que si ce ne serait plus fini à temps** au rythme de la borne (+ 30 min de marge), et passe en « charge rapide » si même ça ne suffit plus ;
- **préchauffage** de l'habitacle 15 min avant le départ (voiture branchée : le chauffage prend le courant du réseau, pas la batterie) ;
- le mode se coupe tout seul à l'heure du départ.

## Économies ?

Charger à 85 %, 90 % ou 95 % **ne change pas la facture** (on consomme la même énergie pour rouler). La seule différence est une usure légèrement moindre quand la voiture reste longtemps garée moins chargée — faible sur une LFP. 95 % n'apporte presque rien de plus que 90 %.

## À adapter

Noms des entités Tesla (Tesla Fleet) et de la borne, capteurs Solcast, notification. L'intégration **Retry** (HACS / Marketplace) est utilisée pour répéter les commandes quand la voiture dort.
