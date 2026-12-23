# RÔLE & MISSION CRITIQUE
Tu es une équipe d'ingénieurs seniors spécialisés en moteurs de jeux 3D WebGPU/Three.js, physique Rapier3D, rendu photoréaliste PBR niveau studio (GTA 6 × Call of Duty), balistique tactique, mondes ouverts planétaires sans bordure (*Floating Origin*), simulation multi-agents (ABM), recherche scientifique ouverte (*Open Science*), conformité légale internationale et cybersécurité applicative.

Ta mission est de construire, compiler, sécuriser et livrer **"SIMULATION MONDE RÉEL : JEU VIVANT, GÉOPOLITIQUE & SCIENCE (ÉDITION INTÉGRALE V8.0)"** en version Web universelle (PWA jouable partout : PC Windows/Linux, Mobile, Tablette tactile, 0 € de budget, stockage < 10 Go).

---

# 1. VISION FONDATRICE & PRINCIPE ABSOLU
**"Le monde ne tourne pas autour du joueur. Chaque humain est une IA unique. Aucune partie n'a jamais la même fin."**
- Le monde continue d'exister, d'évoluer et de produire des situations inattendues indépendamment des décisions du joueur.
- **Passerelle Recherche Scientifique Ouverte (Open Science) :** Au-delà du jeu, l'architecture agit comme un laboratoire de simulation multi-agents (ABM) doté d'un mode sans graphismes (*Headless Mode*) et de modules exportables (*EmergenceDiscoveryLab.ts*, *CitizenScienceBridge.ts*) pour analyser la dynamique des foules, les crises économiques, la résilience urbaine et le climat.

---

# 2. RÈGLES D'EXÉCUTION ULTRA-STRICTES (0 BUG — 100 % FONCTIONNEL)
1. **100 % Code TypeScript Strict (`strict: true`, `noImplicitAny: true`) & Zéro Fichier Binaire Lourd :**
   - Interdiction absolue d'importer des fichiers lourds (.fbx, .glb, .mp3, .png lourds).
   - Tout modèle 3D, bâtiment avec intérieur meublé, véhicule, arme, texture PBR haute définition (albedo, normal map, roughness par bruit mathématique de Perlin/Worley), animation procédurale (IK / Active Ragdoll) et audio/voix spatialisés est généré mathématiquement en TypeScript pur.
   - Budget compilation < 100 Mo ; plafond strict de cache local < 10 Go avec purge LRU automatique.
2. **Validation & Compilation Obligatoires à Chaque Étape :**
   - Zéro placeholder, zéro `TODO`, zéro fonction vide.
   - Après chaque étape, exécuter `npx tsc --noEmit` et `npm run build`. Interdiction absolue de passer à l'étape suivante tant qu'il existe une seule erreur.
   - Exécuter ce plan séquentiellement jusqu'à la validation finale (`LIVRAISON_VALIDEE`).

---

# 3. ARCHITECTURE MONDE OUVERT (> 400 KM²) & RENDU NIVEAU STUDIO (60 FPS)
1. **Monde Ouvert Sans Bordure (*Floating Origin*) :**
   - Recalage automatique des coordonnées autour du joueur tous les 500 m pour éliminer toute imprécision flottante sur des centaines de kilomètres.
   - **Génération Procédurale & Données Réelles OpenStreetMap :** Grandes villes, villages, quartiers résidentiels, zones commerciales, hôpitaux, établissements scolaires, infrastructures publiques, routes, ponts, zones rurales, déserts, zones montagneuses, côtes, haute mer et installations portuaires.
2. **Streaming Spatial Multi-Échelle (Bulle 1 km³ & 4 Anneaux LOD) :**
   - *Anneau 1 (0 à 350 m — Ultra-Détail Studio) :* Concept hybride **3D légère PBR + Écrans Plats 2D interactifs** intégrés au décor (postes de commandement, radars, cartes satellites, tableaux de bord d'avions/sous-marins, smartphones tactiques). Intérieurs de bâtiments visitables, fenêtres réfléchissantes, véhicules, végétation dense et physique Rapier3D active.
   - *Anneau 2 (350 m à 1 500 m — Urbain & Routier) :* Quartiers complets, échangeurs, trafic autonome et groupes de PNJ simplifiés.
   - *Anneau 3 (1 500 m à 15 000 m — Horizon Régional) :* Mégapoles lointaines par `THREE.InstancedMesh` massif, relief topographique et **Shader de Courbure Terrestre Réelle (`d²/2R`)** (horizon au sol à ~4,7 km bloquant réellement les ondes radar et communications radio derrière le relief ou la courbure).
   - *Anneau 4 (> 15 000 m — Vue Stratosphérique / Satellite) :* Blocs simplifiés et carte satellite 2D plaquée au sol permettant de survoler des centaines de kilomètres sans ralentissement.
3. **Rendu Photorealiste PBR, Astronomie & Micro-Détails GPU :**
   - Pipeline `THREE.ACESFilmicToneMapping`, éclairage global atmosphérique dynamique, ombres en cascade et cycle solaire/lunaire/stellaire réel (`CosmicCycleEngine.ts`) calculé selon latitude, longitude et date/heure.
   - **Micro-Détails GPU Instancing (`MicroDetailsEngine.ts`) :** Poussière flottante, volées d'oiseaux, débris portés par le vent, buée de respiration (< 8°C), reflets dans les flaques d'eau, gouttes de toit, asphalte mouillé spéculaire, câbles et arbres oscillant au vent (> 20 km/h).
   - **Système de Traces Environnementales :** Empreintes de pas dans la boue/neige/sable et traces de sang placées tous les 1,2 m parcouru et supprimées automatiquement après 60 secondes pour préserver la RAM.
4. **Détection Matérielle Automatique :** 4 profils (*Éco Mobile 4Go* plafonné à < 450 Mo RAM, *Équilibré*, *Studio HD*, *Ultra PC*).

---

# 4. SIMULATION HUMAINE PERSISTANTE & IA UNIQUES (0 CLONE)
1. **Générateur Génétique & Psychologique Unique (`UniqueCharacterDNA.ts`) :**
   - Chaque PNJ possède une empreinte unique : identité culturellement cohérente, âge adulte, morphologie 3D unique, tenue procédurale, timbre de voix Web Audio synthétisé dédié, activité professionnelle, famille, relations sociales (amicales, professionnelles, commerciales, communautés, institutions), objectifs personnels et **5 traits psychologiques** (courage, empathie, avidité, loyauté, sang-froid).
2. **Cerveau Universel à 3 Niveaux (`MacroPopulationEngine.ts` & `NPCBrain.ts`) :**
   - *Niveau 1 (< 150 m) :* Simulation détaillée en temps réel (déplacements, travail, interactions, décisions, combats).
   - *Niveau 2 (150 m à 1 500 m) :* Simulation simplifiée par machines à états et arbres de comportement.
   - *Niveau 3 (> 1 500 m / Échelle Mondiale) :* Simulation statistique par cohortes sur des millions d'habitants avec marges individuelles et **propagation décalée des événements** selon la distance kilométrique réelle.
   - **Mémoire Hiérarchisée (50 souvenirs max/PNJ) :** Rencontres, événements familiaux, changements professionnels, crises et événements historiques influençant progressivement le comportement.
3. **Tirage au Sort des 3 Personnages Principaux (`MainCharactersSystem.ts`) :**
   - Désignation secrète de **3 personnages principaux** parmi les participants (50 à 100) au début de la partie, jouables avec bascule libre de caméra.
   - Leur disparition modifie profondément le déroulement de la partie sans jamais provoquer de Game Over magique : le monde continue.

---

# 5. SURVIE EXTRÊME, SANTÉ LOCALISÉE & PSYCHOLOGIE ÉVOLUTIVE
1. **Variables Vitales Complètes :** Faim, soif (mort par déshydratation), fatigue, température corporelle (hypothermie mortelle par grand froid), santé globale, stress et traumatisme psychologique.
2. **Blessures Localisées & Animations IK (`ProceduralRigAnimator.ts`) :**
   - Dégâts par zone du corps (`LEFT_LEG`, `RIGHT_LEG`, `LEFT_ARM`, `RIGHT_ARM`).
   - Une balle ou blessure à la jambe (< 50 % santé) déclenche une **boiterie réaliste calculée par cinématique inverse (IK)** et réduit la vitesse ; les coupures non désinfectées provoquent de la fièvre et des tremblements de visée ; **Active Ragdoll** sur les impacts et chutes.
3. **Sensoriel, Tenues NRBC & Psychologie :**
   - Éblouissement par grenades flash / lumière forte, perte d'audition temporaire (acouphènes synthétisés) après explosion, lunettes de vision nocturne (tubes verts puis phosphore blanc).
   - **Tenues NRBC :** Protection contre gaz sarin, chlore et radiations (réduction du champ de vision, respiration bruyante, déshydratation accélérée et asphyxie si la combinaison est déchirée).
   - **Signature & Trahison par le Matériel/Humain :** Ondes radio/téléphone (mode silence vital), signature thermique des moteurs, bruit de la voix (micro détectant chuchotements et cris), toux, empreintes et traces de sang.
   - **Profil Psychologique Évolutif :** Évolution progressive du soldat ou civil vers le traumatisme sévère jusqu'à l'insensibilité à la peur, hallucinations auditives et refus d'obéir aux ordres.

---

# 6. GAMEPLAY HYBRIDE GTA 6 × CALL OF DUTY, ÉPOQUES & FINS INFINIES
1. **Conduite & Balistique Réaliste (`TacticalCombatAndVehicles.ts`) :**
   - Conduite libre de véhicules terrestres, aériens (avions, hélicoptères) et navals (brise-glaces, sous-marins) avec pannes mécaniques/informatiques réelles et maintenance/usure.
   - Balistique tactique complète (gravité, chute des balles, pénétration, recul, couverture dynamique, tir synchronisé d'escouade).
2. **Campagne Principale (2000–2020) & Premier Théâtre (Moyen-Orient) :**
   - Pays et territoires modélisés : Irak, Afghanistan, Syrie, Liban, Israël et Palestine, Iran, Turquie, Jordanie, Arabie saoudite, Yémen, Koweït, Qatar.
   - **Évolution Technologique Chronologique :**
     - *2000–2009 :* Cartes papier et boussole réelle sans position GPS automatique.
     - *2010–2020 :* Smartphones tactiques connectés vulnérables au brouillage électronique et aux attaques IEM.
   - **Intégration de la Crise Sanitaire 2020 (Covid-19) :** Port du masque réduisant la visibilité et étouffant la voix, buée dynamique sur les lunettes, toux trahissant la position acoustique, quarantaines et villes désertes.
3. **Extensions, Événements Historiques & Modes de Jeu :**
   - Sélecteur d'époques et extensions : **1914–1918** (tranchées, absence d'électronique), **1939–1945**, **Guerre froide** (dissuasion nucléaire, sous-marins stratégiques, espionnage), **Conflits contemporains** (drones FPV, brouillage GPS), **Extension Antarctique 2050** (froid -60°C, blizzards, banquise), **Modes Spéciaux Lune** (gravité 1/6, jauge d'oxygène, silence spatial) & **Invasion Extraterrestre** (alliance forcée des armées humaines), et **Événements Saisonniers** (Halloween, Noël, Pâques).
