# 💌 Site pour Louna

Un site romantique avec une énigme pour révéler un message d'amour.

## 🚀 Mettre en ligne sur Render (gratuit)

### 1. Prépare ton dépôt GitHub
1. Va sur [github.com](https://github.com) et crée un **nouveau dépôt** (ex: `louna-site`)
2. Uploade les 3 fichiers : `server.js`, `package.json`, et le dossier `public/` avec `index.html`
   - Tu peux glisser-déposer les fichiers directement sur GitHub

### 2. Déploie sur Render
1. Va sur [render.com](https://render.com) et crée un compte gratuit
2. Clique sur **"New +"** → **"Web Service"**
3. Connecte ton compte GitHub et sélectionne ton dépôt `louna-site`
4. Remplis les champs :
   - **Name** : `louna-site` (ou ce que tu veux)
   - **Environment** : `Node`
   - **Build Command** : `npm install`
   - **Start Command** : `npm start`
   - **Instance Type** : `Free`
5. Clique **"Create Web Service"**
6. Render va build et déployer automatiquement → tu auras une URL du style `louna-site.onrender.com` 🎉

## 📁 Structure des fichiers
```
louna-site/
├── server.js          ← serveur Express
├── package.json       ← dépendances Node.js
└── public/
    └── index.html     ← le site complet
```

## 🧩 L'énigme
> « Je commence la nuit, je finis le matin, je suis dans l'amour mais pas dans le destin. Qui suis-je ? »

**Réponse acceptée** : `n` ou `la lettre n`  
(La lettre **N** est dans **Nuit** et **matiN**, dans **amour** → a**m**o**u**r → non, dans a**m**o**u**r il n'y a pas de N… mais dans **N**uit, mati**N** → oui !)

Tu peux modifier la réponse dans `public/index.html` à la ligne :
```js
const ACCEPTED = ['la lettre n', 'n', 'la lettre "n"', "la lettre n", 'lettre n'];
```

## 💡 Modifier le message
Dans `public/index.html`, cherche `Je t'aime` et `Louna` pour personnaliser le texte de révélation.
