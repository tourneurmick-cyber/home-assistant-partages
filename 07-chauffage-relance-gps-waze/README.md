# Chauffage : relance anticipée au retour (GPS de la Tesla + Waze)

Quand la maison est vide, le chauffage est coupé (ou réglé hors gel). Le but : **qu'il fasse chaud en rentrant**, sans chauffer pour rien.

## Trois signaux

| Signal | Quand | Source |
|---|---|---|
| Proximité (non fourni ici) | un GSM à moins de 2,5–6 km se rapproche | intégration **Proximité** |
| **Destination Tesla** | la maison est la destination du GPS et l'arrivée prévue est plus proche que le temps de chauffe | intégration **Tesla Fleet** (`device_tracker…_destination`, `sensor…_temps_pour_arriver`) |
| **Waze** | absence de plus d'**un jour** : une personne se rapproche depuis 10 min et son temps de route est inférieur au temps de chauffe | intégration **Temps de trajet Waze** (une par personne, origine = son `person.*`, destination = `zone.home`) |

Le **temps de chauffe nécessaire** est estimé : `20 min + 60 × (19,5 − T° salon) / vitesse`, la vitesse de montée allant de 0,5 °C/h (gel) à 1,3 °C/h (doux), borné entre 30 et 180 minutes. À ajuster selon votre maison.

## Pourquoi « plus d'un jour » pour Waze ?

Pour une absence de quelques heures, la maison n'a pas eu le temps de refroidir : la règle de proximité (quelques km) suffit. Après plusieurs jours, il faut relancer bien plus tôt, et c'est là que Waze (ou la destination Tesla) est utile.

## Recharges Tesla

Sur un long trajet, la voiture **s'arrête à un Superchargeur** : l'arrivée prévue recule de 30 à 45 minutes. Aucune relance n'est donc faite tant que la voiture charge (`sensor.tesla_model_3_en_charge` = `charging`/`starting`). Dans notre installation complète, une relance déjà faite n'est pas annulée pendant la recharge.

## Mise en place Waze

Paramètres → Appareils et services → Ajouter → **Temps de trajet Waze** : origine `person.xxx`, destination `zone.home`, région Europe. Une intégration par personne → `sensor.trajet_maison_<nom>` (minutes).
