# Echo Show 15 : un tableau Home Assistant toujours affiché

L'Echo Show 15 peut afficher un tableau Home Assistant dans son navigateur **Silk**, mais Silk a la mauvaise habitude de se **fermer** après ~10 minutes, de se **mettre en pause** (la page reste affichée mais ne se met plus à jour) ou de laisser l'**écran se mettre en veille**. Trois protections complémentaires règlent ça.

## 1. Vidéo noire en boucle (anti-veille de l'écran)

Une carte **iframe de 4 pixels**, invisible, lit en boucle une petite vidéo noire muette (`www/eveil/index.html` + `noir.mp4`). Tant qu'une vidéo joue, l'écran ne s'éteint pas.

- Copier `www/eveil/index.html` et `www/eveil/noir.mp4` (fournis) dans `/config/www/eveil/`.
  (Pour le refaire : `ffmpeg -f lavfi -i color=black:s=16x16:d=2 -c:v libx264 -pix_fmt yuv420p noir.mp4`)
- Ajouter la carte iframe de `carte_signe_de_vie.yaml` (nécessite **card-mod**).

⚠️ L'outil Spook signale `/local/eveil/noir.mp4` comme « fichier public non utilisé » car il est appelé par la page HTML et pas directement par le tableau : c'est une fausse alerte, à ignorer.

## 2. Son de silence toutes les 4 minutes (anti-fermeture de Silk)

Silk se ferme s'il ne se passe « rien ». Un son de **silence** de 2 s joué toutes les 4 min sur le lecteur **Browser Mod** du tableau suffit.

- Copier `www/sons/silence.wav` (fourni) dans `/config/www/sons/`.
  (Pour le refaire : `ffmpeg -f lavfi -i anullsrc=r=22050:cl=mono -t 2 silence.wav`)
- Après chaque réouverture de Silk, **toucher l'écran une fois** : les navigateurs bloquent le son tant qu'on n'a pas interagi.

## 3. Signe de vie + réouverture automatique

Quand Silk est en **pause**, les capteurs Browser Mod restent figés sur « visible » : impossible de le détecter. La carte invisible de `carte_signe_de_vie.yaml` envoie donc l'heure chaque minute dans `input_datetime.echo_signe_de_vie_du_tableau`. Plus de signe de vie depuis 3 min → l'automatisation rouvre le tableau.

**Réouverture** : HA envoie une commande texte à l'Echo (intégration officielle **Alexa Devices**, action `alexa_devices.send_text_command`) qui déclenche une **routine/compétence Alexa** ouvrant l'URL du tableau dans Silk. À créer selon votre installation (par exemple une compétence « Tableau maison »).

⚠️ **Pas plus d'une commande toutes les 20 minutes** : Amazon bloque temporairement le compte (« Too Many Requests ») si on lui en envoie trop.

## Fermer une fenêtre Browser Mod de façon fiable

Une pause de Silk peut faire perdre un ordre de fermeture de popup : on ferme donc **plusieurs fois** (tout de suite, puis après 20 s, 70 s, 3,5 min et 10 min), et on referme aussi quand l'Echo « se réveille » (retour du signe de vie).

## À adapter

Noms des entités Browser Mod (`sensor.echoshow_browser_path`, `…_visibility`, `media_player.echoshow`), chemin du tableau (`/tableau-echo`), `device_id` de l'Echo et phrase de la routine Alexa.
