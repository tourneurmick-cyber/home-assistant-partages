# Chauffage pièce par pièce selon le réveil (vitesse de chauffe apprise)

Le but : **chaque pièce est chaude à l'heure où on se lève**, sans chauffer des heures pour rien, et sans encoder d'horaire de chauffage. **Ce sont les réveils qui décident.**

## Comment ça marche

1. **Le réveil du jour** (`sensor.premier_reveil`) est lu dans les **réveils Sonos** (`switch.sonos_alarm_*`) :
   - d'abord un **réveil exceptionnel** (`input_datetime` + `input_boolean`), qui sonne même en congés ;
   - sinon le réveil d'une pièce de zone `chambre`, sinon celui du `salon` ;
   - aucun réveil en **congés**, en **mode absent** ou un **jour férié** belge (macros du dossier 05) → programme de repos.
2. **Chaque pièce calcule son heure de départ** (`sensor.chauffe_pieces`, attribut `departs`) :
   `départ = réveil − (10 min + 60 × (cible − température actuelle) / vitesse)`, borné entre 15 min et une avance maximale.
3. **Chaque matin, la vitesse de chauffe réelle est mesurée** (°C/h, de l'heure de départ jusqu'à la cible) et la vitesse retenue est mise à jour : 70 % ancienne + 30 % mesure du jour. En une semaine, chaque pièce a « sa » vitesse.
4. Le **thermostat du salon** suit son propre calcul (`sensor.depart_chauffe`) et le script `chauffage_consigne_du_moment` ; les **vannes thermostatiques** des autres pièces suivent l'automatisation « vannes des pièces ».

| Pièce | Cible au réveil | Avance max |
|---|---|---|
| Salon | 19,5 °C | 150 min |
| Salle de bain | 20,5 °C (consigne 21 °C jusqu'au réveil + 30 min) | 150 min |
| Chambre parents | 18 °C | 150 min |
| Chambres des enfants | 18 °C | 150 min s'ils dorment à la maison, sinon 60 |
| Entrée | 18 °C | 60 min (choix : un petit retard est accepté) |

Une fois l'heure de départ passée, elle est **figée** : sinon, la pièce se réchauffant, le calcul reculerait sans arrêt.

## L'après-midi (jours de travail)

Pas de calcul ici, des heures fixes choisies pour que ce soit chaud **au bon moment** et non « à partir de » :

- **Salon** : 19,5 °C demandé dès **14h00** → atteint vers 15h30-16h (≈ 0,7 °C/h) ; 20 °C à 18h00.
- **Salle de bain** : 19,5 °C de 14h00 à 15h30, puis **21 °C de 15h30 à 18h30** → 20,5-21 °C au plus tard vers 17h.

## Résultats observés (décembre 2026, 0 à 5 °C dehors)

Avant l'apprentissage, une chambre arrivait à 18 °C **19 min après** le réveil ; deux jours plus tard, **4 min avant**. La salle de bain est à 20,5 °C ~10 min avant le réveil et y reste plus d'une heure.

## À adapter

- Les capteurs de température (`sensor.temperature_salon`, `sensor.temperature_salle_de_bain`, `sensor.vanne_*_temperature`), le thermostat (`climate.thermostat`), les vannes (`climate.vanne_*`), `person.enfant_1/2`, `input_boolean.mode_absent` et `binary_sensor.quelqu_un_a_la_maison`.
- Les **zones** (areas) de vos enceintes Sonos : `chambre` et `salon` dans le modèle.
- Les cibles et les avances maximales (dictionnaire `R` en tête des attributs).
- L'automatisation des vannes est **simplifiée** : notre version complète gère aussi les fenêtres ouvertes, l'anti-gel et le retour d'absence (dossier 07).

## Bon à savoir

- Le capteur `Chauffe pièces` se recalcule chaque minute (déclencheur `time_pattern`) : c'est voulu, il doit « se souvenir » de ses mesures dans ses propres attributs (`this.attributes`).
- Les vitesses démarrent à des valeurs prudentes (0,9 à 1,5 °C/h) : les premiers matins peuvent être un peu en retard.
- Une vanne Zigbee/Matter qui ne répond pas un matin fausse une mesure : la moyenne glissante (30 %) limite l'effet.
