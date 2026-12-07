ANIME RUSH — VERSION 10 100 % INTERNE

Installation :
1. Décompresse entièrement cette archive.
2. Envoie TOUS les fichiers et dossiers à la racine de ton site Cloudflare.
3. Ouvre index.html depuis ton site.

Moteur 3D :
- Three.js 0.160.0 inclus localement (three.module.js).
- GLTFLoader inclus localement avec BufferGeometryUtils.
- Aucun CDN ou import réseau pour le moteur 3D ou le chargeur GLB.
- Les 4 voitures GLB sont incluses localement : comet.glb, vortex.glb, blaze.glb, phantom.glb.

Le jeu n'a pas besoin d'Internet pour télécharger le moteur 3D, le chargeur ou les modèles.
La connexion réseau reste nécessaire uniquement pour les fonctions en ligne/multijoueur si elles sont utilisées.

IMPORTANT : ne téléverse pas seulement index.html. Garde l'arborescence complète :
index.html
three.module.js
examples/jsm/loaders/GLTFLoader.js
examples/jsm/utils/BufferGeometryUtils.js
comet.glb / vortex.glb / blaze.glb / phantom.glb
\n\nV11 - diagnostic de démarrage :\nLe moteur et les modèles restent intégrés localement. Le message ne prétend plus qu’une connexion Internet est requise pour Three.js. Three.js 0.160 utilise WebGL 2 ; si le téléphone ou le navigateur ne fournit pas WebGL 2, le rendu 3D ne peut pas démarrer sur cet appareil avec cette version du moteur. Utiliser Chrome à jour et tester la prise en charge WebGL 2.\n