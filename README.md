# 🏛️ HMSA-2046 — Musée des Réussites de l'Humanité (2006–2046)

> *« Attention toutefois : vos souvenirs du futur commencent déjà à s'effacer. Le temps presse. »*

**URL de production :** `https://jayed.tech`  
**Équipe :** `Rayen Slama et Anas Jayed` — Nuit de l'Info 2026 (20e édition)

---

## 📖 Le Concept

**HMSA-2046 (Human Memory Storage Archive)** est un **Musée des Réussites de l'Humanité (2006–2046)** encapsulé dans une interface rétro **Windows 98** (`98.css`) avec **Internet Explorer 6**, un explorateur de fichiers, un Bloc-notes, un jumeau numérique IoT et l'assistant IA **M.E.M.O.-46**.

Les visiteurs y explorent les avancées scientifiques, inventions du Concours Lépine, initiatives citoyennes et découvertes marquantes de 2006 à 2046 — tout en veillant à stabiliser les archives avant que les souvenirs les plus anciens ou fragiles ne s'effacent.

### Parcours Utilisateur
1. **Boot CRT & Bureau Windows 98 :** Après l'écran de démarrage (`HMSA-BIOS v4.6`) et la série de fenêtres d'alerte d'archives (fermables une à une ou via `Tout fermer`), le visiteur accède au bureau Windows 98.
2. **Musée dans Internet Explorer 6 (`/museum.html`) :** Portail style annuaire web 2004 regroupant **5 salles thématiques** (*Fondations*, *Savants Fous & Concours Lépine*, *Collectifs & Hasards Heureux*, *Horizons 2034–2046*, *Collections Insolites*), une recherche en direct et une **Visite Guidée en 5 étapes**.
3. **Instabilité & Sauvegarde Mémoire (Casse-site) :** À mesure que le visiteur explore le musée, l'instabilité grimpe jusqu'à déclencher le mini-jeu de récupération mémoire, puis la restauration définitive via la **Corbeille (`Recycle Bin`)** sur le bureau Windows 98.
4. **Accessibilité :** Bouton `♿ Mode Accessible` disponible en permanence dans la barre supérieure pour désactiver les effets de dégradation et passer en lecture haute lisibilité.

---

## 🏆 Guide Rapide pour les Jurys des Défis

### 1. 💥 Casse-site (Capgemini)
* **Concept :** Dégradation progressive et interactive de l'interface au fil de l'exploration (ou de la Visite Guidée en 5 étapes), accompagnée d'une jauge **Instabilité (`0% → 100%`)**.
* **Mécanique :**
  * **40–69 %** : inclinaison légère des fiches et bannière d'alerte.
  * **70–89 %** : parasites visuels, texte dégradé et boutons qui esquivent brièvement le curseur.
  * **75 %+** : toast d'alerte système Windows 98 (`ALERTE MÉMOIRE 0x2046`).
  * **90–100 %** : effondrement critique (`decay-critical` : basculement visuel des blocs de l'interface).
  * **95–100 %** : déclenchement du **mini-jeu de sauvegarde mémoire** (cliquer sur 5 fragments mémoire verts), puis invitation à ouvrir la **Corbeille (`Recycle Bin`)** pour cliquer sur **`Restaurer les souvenirs`**.
* **Sécurité / Accessibilité :** Le bouton **`♿ Stabiliser sans jouer`** dans le mini-jeu et le bouton **`♿ Mode Accessible`** en haut de page restaurent immédiatement une lecture parfaitement stable.

---

### 2. 📡 Objet Connecté & Jumeau Numérique (myDiL — EPSI Lille)
* **Identité de l'objet :** **`Chrono-Balise HMSA-01`** (accessible depuis l'icône **`Chrono-Balise IoT`** du bureau Windows 98, le menu *Start*, la barre IE6, `/twin.html` ou le HUD de chaque fiche `/memory?id=...`).
* **Rôle & Emplacement :** Prototype FabLab myDiL (boîtier PETG imprimé 3D, façade PMMA découpée au laser, ESP32-S3, BME280, micro MEMS, photodiode 650 nm, anneau NeoPixel 16 LEDs, relais de stabilisation). Installée sur les bornes d'exposition de chaque salle du musée (`HMSA-01-A` à `D`), elle protège les souvenirs du futur contre l'effacement et veille à la conservation des œuvres comme au confort sonore des visiteurs.
* **Grandeurs mesurées & seuils :**
  * **Dérive Mémorielle** (`%`, seuil critique `≥ 75%`)
  * **Température de Conservation** (`°C`, seuil critique `≥ 26.5°C`)
  * **Ambiance Sonore Salle** (`dB`, seuil critique `≥ 72 dB`)
  * **Intégrité Verre Mémoriel** (`%`, seuil bas critique `≤ 85%`)
* **Simulation & Temps réel (`1 Hz`) :** Modèle physique crédible combinant cycles périodiques lents, processus d'Ornstein-Uhlenbeck (dérive lisse à retour à la moyenne), bruit gaussien Box-Muller et corrélation entre capteurs, affiché via un boîtier SVG animé (écran OLED + anneau NeoPixel + ventilateur), 4 jauges SVG et une courbe oscilloscopique Canvas 2D.
* **Réaction au seuil & Test Jury :** Cliquez sur le bouton **`Simuler un dépassement`** (sur `/twin.html` ou dans le HUD d'une fiche `/memory?id=...`) pour provoquer immédiatement un dépassement critique : alarme visuelle rouge, passage en alerte sur l'OLED et le NeoPixel, entrée horodatée dans le journal IoT, réaction de M.E.M.O.-46, bip sonore optionnel, puis enclenchement automatique du **relais de stabilisation** qui ramène les mesures à la normale.

---

### 3. 💻 curl-moi ça (Othila Academy)
Le serveur Express détecte automatiquement les clients en ligne de commande via les en-têtes `User-Agent` (`curl`, `wget`, `httpie`) ou `Accept: text/plain`, et renvoie une interface terminal **UTF-8 formatée sur 80 colonnes avec couleurs ANSI** (sans HTML). Ajoutez `?plain=1` pour désactiver les séquences ANSI.

#### Commandes de test :
```bash
# 1. Écran d'accueil (bannière ASCII + salles thématiques + catalogue)
curl -sL --max-time 10 https://jayed.tech

# 2. Rechercher ou filtrer par salle
curl -sL --max-time 10 "https://jayed.tech/?q=reves"
curl -sL --max-time 10 "https://jayed.tech/?wing=horizons"

# 3. Lire une fiche archive complète avec ASCII art et navigation
curl -sL --max-time 10 https://jayed.tech/memory/2036-maitrise-reves

# 4. Suivre la Visite Guidée en 5 étapes depuis le terminal
curl -sL --max-time 10 https://jayed.tech/tour/1

# 5. Poser une question à l'assistant IA M.E.M.O.-46 en POST
curl -sL -X POST -d "Parle-moi de K2-18b" https://jayed.tech/ask
```

---

### 4. 🤖 IA qu'à demander (Cyberg)
* **Assistant intégré (`M.E.M.O.-46`) :** Widget animé inspiré de Clippy (Office 97) présent sur le bureau Windows 98 et dans le musée. Propulsé via `POST /api/curator` par **Gemma 4 31B** avec bascule automatique sur **Qwen 3.8** et mode de secours local hors-ligne (`data/archive.json`).
* **Serveur MCP (Model Context Protocol — JSON-RPC 2.0) :**
  * Accessible en HTTP sur `POST /mcp` et en stdio via `npm run mcp`.
  * Expose 3 outils : `search_archive`, `read_memory` et `list_guided_tour`.

---

## 🛠️ Installation & Lancement Local

```bash
cp .env.example .env
npm install
npm run dev
```

* Interface web : `http://localhost:3000`
* Jumeau numérique IoT : `http://localhost:3000/twin.html` (ou `/twin`)
* Mode terminal : `curl -sL http://localhost:3000`
* Serveur MCP stdio : `npm run mcp`

---

## 📁 Structure du Projet

* `data/archive.json` — Source de vérité des fiches d'archives (2006–2046), presets Digital Twin et réponses de secours.
* `server/index.js` — Serveur Express, routage CLI/web, API REST (`/api/archive`, `/api/memories/:id`, `/api/curator`, `/mcp`).
* `server/ascii-router.js` — Interface terminal ANSI 80 colonnes (`curl-moi ça`).
* `server/ai-curator.js` & `server/mcp-server.js` — Proxy IA Gemma 4 / Qwen 3.8 et serveur MCP JSON-RPC 2.0.
* `public/index.html`, `public/js/boot.js`, `public/js/desktop.js` — Boot CRT et bureau Windows 98 / Internet Explorer 6.
* `public/museum.html`, `public/memory.html`, `public/js/app.js` — Portail du musée, recherche, fiches détaillées et Visite Guidée.
* `public/twin.html`, `public/js/twin-engine.js`, `public/js/twin-lab.js`, `public/js/twin.js` — Jumeau numérique **Chrono-Balise HMSA-01** et HUD par fiche.
* `public/js/decay.js` — Dégradation progressive et mini-jeu de récupération mémoire (`Casse-site`).
* `public/js/curator.js` — Compagnon interactif **M.E.M.O.-46** (Clippy).

Licensed under the MIT License
