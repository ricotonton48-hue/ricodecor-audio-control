RIC'ODÉCOR AUDIO CONTROL — prototype 0.1

CONTENU
- index.html : interface de l'application
- app.js : carte, saisie des mesures, sauvegarde locale et export JSON
- manifest.webmanifest : paramètres d'installation PWA
- sw.js : cache hors connexion

UTILISATION
1. Décompresser le ZIP.
2. Héberger les fichiers sur un site HTTPS (par exemple le dépôt GitHub Pages déjà utilisé pour vos applications) pour installer la PWA.
3. Ouvrir l'adresse une première fois avec Internet afin que le service worker mette les fichiers en cache.
4. Ajouter à l'écran d'accueil depuis Chrome.
5. Ouvrir ensuite l'application sans connexion.

IMPORTANT
- La longueur de la place est réglable entre 100 et 300 m.
- La largeur est modifiable séparément : la valeur initiale de 100 m est un exemple, à remplacer par la largeur réelle.
- Le plan est schématique, pas une carte GPS/topographique.
- Les mesures dB du téléphone sont indicatives et dépendent du microphone. Un sonomètre calibré est recommandé.
- Le test vocal est une vérification humaine (clair / partiel / non compris), pas une mesure STI/STIPA certifiée.
- L'impression PDF utilise la fonction d'impression du navigateur : choisir « Enregistrer au format PDF ».
- Les données restent dans le stockage local du navigateur. Exporter régulièrement le JSON pour faire une sauvegarde.

Ce prototype ne pilote pas les haut-parleurs et ne mesure pas automatiquement à distance. Il sert à organiser les points de contrôle, noter les mesures et établir un rapport.
