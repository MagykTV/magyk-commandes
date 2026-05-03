# 🧡 MAGYK TV — Grimoire des Commandes

Site statique listant toutes les commandes du chat Twitch MagykTV.

---

## 📁 Structure

```
magyk-commandes/
├── index.html              ← Vue PUBLIQUE (Public + VIP+)
├── mods.html               ← Vue MODS (toutes les commandes, URL secrète)
├── commands.json           ← Données source (124 commandes)
├── A_NETTOYER_SB.md        ← Liste de ce qu'il faut virer dans SB
└── README.md               ← Ce fichier
```

---

## 🌐 Les 2 vues

### `index.html` (vue publique)
- Affiche : commandes **Public** + **VIP+** uniquement
- Mod / Streamer : invisibles
- URL : `https://[ton-username].github.io/magyk-commandes/`
- À partager avec tes viewers

### `mods.html` (vue mods, URL secrète)
- Affiche : **toutes les commandes**
- Avec badges clairs Public/VIP+/Mod/Streamer
- URL : `https://[ton-username].github.io/magyk-commandes/mods.html`
- À donner uniquement à tes mods en privé

---

## 🚀 Mettre en ligne sur GitHub Pages

### Étape 1 — Compte GitHub
Va sur [github.com](https://github.com) → Sign up.

### Étape 2 — Crée le repo
1. Click le `+` en haut à droite → **New repository**
2. Nom : `magyk-commandes`
3. **Public** ✅
4. Ne coche pas "Add README"
5. **Create repository**

### Étape 3 — Upload les fichiers
Sur la page du repo vide :
1. Click **uploading an existing file**
2. Drag-drop **TOUS** les fichiers (index.html, mods.html, commands.json, etc.)
3. Scroll en bas → **Commit changes**

### Étape 4 — Active GitHub Pages
1. Onglet **Settings** du repo
2. Menu de gauche → **Pages**
3. Source : **Deploy from a branch**
4. Branch : **main** + **/ (root)**
5. **Save**

### Étape 5 — Attends ~1 min puis teste

URL publique : `https://[username].github.io/magyk-commandes/`
URL mods : `https://[username].github.io/magyk-commandes/mods.html`

### Étape 6 — Partage
- **Vue publique** : panel Twitch (Description), Discord public
- **Vue mods** : DM Discord à tes mods uniquement

---

## 🌐 Custom domain (optionnel, ~10€/an)

Si tu veux `commandes.magyktv.fr` :
1. Achète le domaine
2. GitHub repo → Settings → Pages → "Custom domain"
3. Crée un CNAME chez ton registrar pointant vers `[username].github.io`
4. Active "Enforce HTTPS"

---

## 🔄 Mettre à jour le site

### Modifier une description
1. Ouvre `index.html` ou `mods.html` dans un éditeur (VS Code, Notepad++)
2. **Ctrl+F** → cherche le trigger (ex: `!gamble`)
3. Modifie la description directement
4. Save → upload le fichier modifié sur GitHub

### Ajouter une nouvelle commande
1. Ouvre `commands.json`
2. Copie-colle un objet existant et adapte-le
3. Sauvegarde
4. **Ré-injecte le JSON dans index.html ET mods.html** (search `const COMMANDS = ` et remplace)
5. Re-upload

**Méthode plus propre** : me demander de régénérer le site quand tu as des changements.

---

## 📋 Ce qui a été fait

✅ 143 commandes scannées depuis ton export Streamer.bot
✅ Doublons et commandes mortes retirés (~13 supprimées)
✅ Catégorisation en **6 catégories** (au lieu de 13)
✅ Permissions clarifiées (Public / VIP+ / Mod / Streamer)
✅ Tri par **fréquence d'usage** (pas alphabétique)
✅ 2 vues : publique vs mods
✅ Style Magyk : dark + orange + Cormorant Garamond italique

**124 commandes finales** dans le grimoire.

---

## 🧹 À nettoyer dans Streamer.bot

Voir `A_NETTOYER_SB.md` pour la liste détaillée des doublons et corrections à faire.

---

## 🎨 Personnalisation

Couleurs dans le CSS (en haut, dans `:root`) :
```css
--magyk: #ff8c1a;          /* Orange signature */
--bg-void: #08070b;        /* Noir profond */
```

---

## 🧡 Made for the Magyk Family

Pas de tracking, pas de pub, pas de cookies. Juste un grimoire propre, hébergé gratuitement.
