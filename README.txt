ANIME RUSH — VERSION 10 100 % INTERNE

Installation :
1. Décompresse entièrement cette archive.
2. Envoie TOUS les fichiers et dossiers à la racine de ton site Cloudflare.
3. Ouvre index.html depuis ton site.

Moteur 3D :
- Three.js 0.160.0 inclus localement (three.module.js).
- Aucun CDN ou import réseau pour le moteur 3D.
- Les 4 voitures GLB sont incluses localement : comet.glb, vortex.glb, blaze.glb, phantom.glb.
- ATTENTION : examples/jsm/loaders/GLTFLoader.js et examples/jsm/utils/BufferGeometryUtils.js sont absents de ce dépôt. Sans ces deux fichiers (version three@0.160.0), les voitures GLB ne se chargent pas et le jeu utilise automatiquement les modèles procéduraux de secours.

V14 – Mode 2D de secours + sons :
- Si WebGL 2 est indisponible ou que le moteur 3D échoue, le jeu démarre automatiquement en MODE 2D (canvas) : même gameplay (trafic, pièces, obstacles, turbo, pouvoirs, records, régions). Aucune dépendance WebGL.
- Effets sonores générés en WebAudio (moteur, pièces, impacts, pouvoirs, compte à rebours). Touche M pour couper le son.
- Pause automatique quand l’onglet perd le focus.

Code (V13) :
- Minimap : la route (statique) est dessinée une seule fois dans un canvas cache — seuls les points joueurs/rival sont redessinés.
- Gestion de la perte de contexte WebGL (message + bouton recharger au lieu d'un écran figé).
- Nettoyage des hitboxes orphelines à la suppression des objets 3D.
- Suppression de l'allocation d'objet par image dans la boucle de physique.
- Affichage des vies cohérent (cœurs pleins + vides) dès le départ de course.

Rendu (V12) :
- Ciel dégradé par région + brouillard assorti.
- Réflexions PBR (environnement PMREM généré depuis le ciel) sur les carrosseries.
- Ombres dynamiques qui suivent le joueur sur toute la piste (2048 px sur desktop).
- Éclairage et ambiance (soleil/hémisphère) adaptés à chaque région.

Le jeu n'a pas besoin d'Internet pour télécharger le moteur 3D, le chargeur ou les modèles.
La connexion réseau reste nécessaire uniquement pour les fonctions en ligne/multijoueur si elles sont utilisées.

IMPORTANT : ne téléverse pas seulement index.html. Garde l'arborescence complète :
index.html
three.module.js
examples/jsm/loaders/GLTFLoader.js (à ajouter — three@0.160.0)
examples/jsm/utils/BufferGeometryUtils.js (à ajouter — three@0.160.0)
comet.glb / vortex.glb / blaze.glb / phantom.glb
\n\nV11 - diagnostic de démarrage :\nLe moteur et les modèles restent intégrés localement. Le message ne prétend plus qu’une connexion Internet est requise pour Three.js. Three.js 0.160 utilise WebGL 2 ; si le téléphone ou le navigateur ne fournit pas WebGL 2, le rendu 3D ne peut pas démarrer sur cet appareil avec cette version du moteur. Utiliser Chrome à jour et tester la prise en charge WebGL 2.\n