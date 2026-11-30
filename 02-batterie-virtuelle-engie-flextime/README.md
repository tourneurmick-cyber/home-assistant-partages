# Batterie domestique virtuelle – tarif ENGIE Flextime (Belgique)

Avant d'acheter une batterie, faites-la tourner « pour de faux » pendant quelques semaines : ce package simule toutes les 30 s ce qu'aurait fait une batterie réelle à partir de votre **compteur P1** et calcule le **gain en euros** avec les **vrais prix du moment** (tranches pleines / creuses / super creuses).

## Ce que fait la simulation

- **Surplus solaire** (P1 négatif) → la batterie se charge (jusqu'à sa puissance max).
- **Consommation** (P1 positif) → la batterie restitue, **sauf** :
  - en **super creuses** (l'électricité du réseau y est la moins chère : mieux vaut garder l'énergie pour une heure plus chère) ;
  - pendant la **recharge de la voiture** (une vraie batterie ne doit pas vider son stock dans la voiture).
- **Recharge de nuit** (en semaine, super creuses 1h-7h) jusqu'à une **cible** = capacité − surplus solaire attendu (prévision **Solcast** × 0,85 − 2,5 kWh consommés en journée) : on laisse de la place pour le soleil.
- **Plafond de puissance** : la recharge de nuit est limitée pour que maison + voiture + batterie restent sous le plafond choisi (tarif capacitaire Fluvius).
- **Pas de recharge de nuit le week-end** : l'écart super creuse / creuse (~0,03 €/kWh) est plus faible que l'usure d'une vraie batterie (~0,05 €/kWh).

## Capteurs créés

`sensor.batterie_virtuelle_charge` (%), `…_energie_stockee`, `…_energie_restituee` (kWh), `…_gain` (€), `sensor.cout_electricite_sans_batterie` (€, hors abonnement et capacitaire). Le « coût avec batterie » = coût sans batterie − gain.

## À adapter

- Capacité (`cap`), puissance (`pmax`) et rendement (`eff`) de la batterie visée. Réglé pour une **Zendure SolarFlow 2400 AC+ + AB3000L (5,28 kWh, 2,4 kW)**. Pour une Marstek Venus E : 5 kWh, 2,5 kW.
- Noms des capteurs P1 (puissance en W, négatif = injection ; totaux importés / exportés en kWh), Solcast, borne de recharge, prix ENGIE (lignes `# À ADAPTER`).
- `input_number.batterie_virtuelle_frais_reseau_et_taxes_par_kwh` : part réseau + taxes ajoutée au prix d'achat (≈ 0,10 €/kWh dans notre cas).

## Résultats chez nous (novembre, 4,44 kWc, ~3 450 kWh achetés par an)

Environ **0,70 € par jour** fin novembre (peu de soleil, mais la recharge de nuit en super creuses aide beaucoup en hiver) ; estimation annuelle ~270 € pour 5,28 kWh. Une batterie de 10 kWh n'apportait que ~9 % de plus : une 5 kWh suffit pour ce profil.

## Limites

- Ne simule pas l'écrêtage des pics de puissance, ni la consommation de veille de la batterie (quelques watts).
- Démarrer la simulation vide (`input_text` vide) : elle se remplit seule.
