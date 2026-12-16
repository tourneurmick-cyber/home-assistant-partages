# Batterie Zendure SolarFlow 2400 AC+ pilotée selon ENGIE Flextime

Suite du dossier [02](../02-batterie-virtuelle-engie-flextime) : après la simulation, la vraie batterie (5,28 kWh, 2,4 kW, couplage AC) pilotée par Home Assistant.

## Règles

| Moment (tarif Flextime) | Mode Zendure | Pourquoi |
|---|---|---|
| Tesla en charge (> 1 kW à la borne) | `smart_charging` | ne jamais vider la batterie dans la voiture |
| Semaine 1h–7h (super creuses), sous la cible | `manual` + puissance **négative** (= charge réseau) | recharger au moins cher, juste ce qu'il faut |
| Autres super creuses (dont week-end) | `smart_charging` | charger sur le surplus, ne pas décharger |
| Semaine 11h–17h (creuses) | `smart_charging` | garder l'énergie pour 17h–22h (pleines) |
| Creuses du soir | `smart` jusqu'à 10 % | vider avant la recharge de nuit |
| Heures pleines | `smart` | la batterie couvre la maison (P1 ≈ 0) |

**Cible de la nuit** = capacité − surplus solaire attendu × 0,9 (minimum 20 %) : inutile de remplir la nuit ce que le soleil remplira gratuitement le jour même. La puissance de charge est juste suffisante pour finir vers 7h et **limitée** pour ne jamais faire monter le **pic capacitaire** du mois (maison + batterie ≤ 95 % du pic, au moins 2,5 kW).

## Viser −5 W au lieu de 0 W

L'intégration Zendure vise exactement 0 W au compteur, sans réglage de marge. Le capteur `sensor.p1_pour_batterie` = P1 **+ 5 W** est choisi comme « Capteur P1 » dans les options de l'intégration : elle vise alors −5 W, donc presque jamais d'achat pendant la décharge.

- Avec +20 W, environ 20 W partaient en continu dans le réseau (≈ 15–20 €/an perdus : revendu 13 c€ au lieu d'économiser ~38 c€).
- Avec +5 W : le compteur oscille entre −20 et +10 W, moyenne ≈ −5 W.

## Pièges rencontrés

- Dans l'appli Zendure, **« Ajouter au HEMS » doit rester décoché** : sinon la batterie démarre et s'arrête toutes les 10–20 s (le capteur `hems_state` de l'intégration affiche faussement « off »).
- Choisir le groupe de fusible `owncircuit` (ligne dédiée) : avec `unused`, le gestionnaire affiche « No devices online ».
- Une charge branchée sur la prise hors-réseau de la batterie perturbe le gestionnaire.
- `number.zendure_manager_manual_power` : **négatif = charge**, positif = décharge.
