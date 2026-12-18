# Pédalier Studio : versions à installer

Ce dépôt contient seulement les versions publiées de **Pédalier Studio**, l'app Windows d'Alex pour les pédaliers de
sim racing (calibration, courbes, anti-bruit, télémétrie Le Mans Ultimate). Le code n'est pas ici.

## Installer sans alerte Windows

Ouvre PowerShell (Démarrer › tape « PowerShell » › Entrée) et colle :

```
irm https://github.com/alexismartin1611-cell/pedalier-studio-versions/releases/latest/download/installer.ps1 | iex
```

Le script lit la dernière version, télécharge le zip, vérifie son empreinte SHA-256, installe l'app dans
`Documents\Pedalier Studio` (tes réglages sont gardés si elle y est déjà), crée le raccourci du bureau et lance l'app.

Tu préfères le zip ? Sur [la page de la dernière version](https://github.com/alexismartin1611-cell/pedalier-studio-versions/releases/latest),
télécharge `Pedalier-Studio-<version>.zip`, puis clic droit › Propriétés › coche « Débloquer » avant de le dézipper
(sinon, au lancement, « Windows a protégé votre ordinateur » : Informations complémentaires › Exécuter quand même).

## Mises à jour

L'app cherche les nouvelles versions au lancement (jamais pendant un jeu) et propose de les installer. Chaque version
est signée par Alex : l'app vérifie la signature et l'empreinte du fichier, garde l'ancienne version et la remet toute
seule si la nouvelle ne démarre pas.

## Un souci ?

Dans l'app : Réglages › Dépannage › « Créer un rapport de diagnostic », puis envoie le rapport à Alex. Le mode
d'emploi complet est dans `LISEZMOI.txt`, à côté de l'app.
