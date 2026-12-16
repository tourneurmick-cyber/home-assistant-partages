# Alarmo : fenêtre « Alarme » complète et blocage de l'armement

Une fenêtre (Browser Mod) qui réunit tout ce qui concerne l'alarme, plus une automatisation qui refuse le mode Nuit quand une porte est restée ouverte.

## La fenêtre Alarme (`carte/`)

Ouverte d'un appui sur une tuile (PC ou GSM), elle contient de haut en bas :

1. **alarmo-card** : Désarmé / Absent / Nuit, compte à rebours, messages ;
2. une ligne **« Tout est fermé : prêt à armer »** ou **« Pas prêt : Porte jardin, Garage ouverts »** ;
3. **portes et fenêtres** (vert fermé / rouge ouvert + heure du dernier changement) ;
4. **personnes détectées** par les caméras (Frigate), qui clignotent en rouge ;
5. **détecteurs de fumée** ;
6. **caméras** en direct (advanced-camera-card) avec les derniers événements en vignettes ;
7. **actions** : projecteurs, couper les sirènes (avec confirmation), mode absent, mode test ;
8. **journal** des 24 dernières heures.

Installation : coller `modeles_button_card.yaml` dans les `button_card_templates` du tableau, puis ajouter la carte de `tuile_alarme.yaml`. Sur téléphone : passer les grilles de 4 à 2 colonnes, `size: normal` et `menu: {style: hidden}` pour la caméra.

### ⚠️ Piège : du code `[[[ ]]]` dans une fenêtre Browser Mod

Quand une **button-card** ouvre une fenêtre avec `fire-dom-event` / `browser_mod.popup`, elle **évalue d'abord tous les `[[[ … ]]]` du contenu** de la fenêtre, avec *ses* propres variables. Un `variables.xxx.length` du contenu provoque alors une erreur… et **la fenêtre ne s'ouvre pas du tout** (aucun message à l'écran, seulement `ButtonCardJSTemplateError` dans le journal).

Solution : mettre tout le code dans des **modèles** (`al_capteur`, `al_action`, `al_pret`…) et ne laisser dans le contenu que des cartes « simples » (`template:` + `entity:` + `variables:` sans code).

## Pourquoi ne pas mettre les portes dans Alarmo ?

Alarmo n'a **pas** de mode « empêcher l'armement si ouvert, mais ne jamais déclencher ». Un capteur ajouté déclenche l'alarme (ou lance le délai d'entrée) dès qu'il s'ouvre. Chez nous, ça aurait :

- cassé une autre automatisation (porte ouverte en Absence → notification « C'est nous ? » avec 60 s pour répondre) ;
- provoqué de fausses alarmes le matin en mode Nuit (porte ouverte avant d'avoir allumé une lumière).

D'où l'automatisation ci-dessous, et la ligne « prêt à armer » purement informative dans la fenêtre.

## Automatisation (`packages/alarme_armement_ouvert.yaml`)

Au moment où Alarmo passe en **Nuit** ou **Absence**, si une des ouvertures listées est ouverte :

| Mode | Ce qui se passe |
|---|---|
| **Nuit** | l'alarme est **désarmée** aussitôt, annonce vocale (« Je n'arme pas l'alarme de nuit : la porte de jardin est ouverte ») et notification |
| **Absence** | l'alarme **reste armée** (sinon la maison serait sans protection pendant l'absence) et une notification prévient : « La fenêtre de la buanderie est restée ouverte » |

Fonctionne quelle que soit la façon d'armer (carte, bouton, armement automatique). Utilise `script.notifier` du dossier [05](../05-notifications-et-jours-feries).
