# Academic Forum Live Quiz

## Installation
1. Google Sheet **vide** > Extensions > Apps Script > collez `Code.gs` (changez le PIN).
2. Déployer > Application Web. Exécuter en tant que : **Moi**. Accès : **Tout le monde**. Copiez l'URL `/exec`.
3. Dans `index.html` : `const API = "votre URL /exec";`
4. GitHub : dépôt public > ajoutez `index.html` > Settings > Pages > branche `main`.

## Jouer
- Joueurs : `https://VOTRE-NOM.github.io/forum-quiz/`
- Animateur (tableau de bord) : `https://VOTRE-NOM.github.io/forum-quiz/?host`
- L'animateur entre le PIN, clique « New game », attend les joueurs, puis « Start the game ».

Sans URL `/exec`, le jeu fonctionne en test dans deux onglets du même navigateur (PIN 2026).
