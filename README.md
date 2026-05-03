# 🐾 Aliou Élevage — Site Web

Site web professionnel pour **Aliou**, éleveur d'animaux domestiques au Sénégal (Dakar).

---

## 📋 Description

Un site vitrine one-page moderne, responsive et entièrement statique (HTML + CSS + JS vanilla). Il présente l'élevage d'Aliou, ses animaux disponibles, ses services et un formulaire de contact avec validation.

**Fonctionnalités :**
- 🐾 Catalogue d'animaux avec statuts (disponible / adopté)
- 📱 Responsive mobile-first
- ✨ Animations au scroll
- 📊 Compteurs animés
- 📬 Formulaire de contact avec validation JS
- 🍔 Menu hamburger mobile
- 🎨 Design chaleureux et artisanal

---

## 🗂 Structure des fichiers

```
aliou-elevage/
├── index.html      ← Site complet (HTML + CSS + JS)
├── vercel.json     ← Configuration Vercel
└── README.md       ← Ce fichier
```

---

## 💻 Lancer en local

1. **Cloner le repo :**
   ```bash
   git clone https://github.com/TON_USERNAME/aliou-elevage.git
   cd aliou-elevage
   ```

2. **Ouvrir dans le navigateur :**
   - Double-cliquer sur `index.html`, **OU**
   - Utiliser VS Code avec l'extension **Live Server** → clic droit → *Open with Live Server*

---

## 🚀 Déployer sur GitHub Pages

1. **Créer un repo GitHub** nommé `aliou-elevage` (public)

2. **Pousser les fichiers :**
   ```bash
   git init
   git add .
   git commit -m "🐾 Initial commit - Site Aliou Élevage"
   git branch -M main
   git remote add origin https://github.com/TON_USERNAME/aliou-elevage.git
   git push -u origin main
   ```

3. **Activer GitHub Pages :**
   - Aller dans **Settings** → **Pages**
   - Source : `Deploy from a branch`
   - Branch : `main` / `/ (root)`
   - Cliquer **Save**

4. Ton site sera disponible sur :
   `https://TON_USERNAME.github.io/aliou-elevage`

---

## ⚡ Déployer sur Vercel (recommandé)

### Option A — Via l'interface web (le plus simple)

1. Aller sur [vercel.com](https://vercel.com) et se connecter avec GitHub
2. Cliquer **"Add New Project"**
3. Sélectionner le repo `aliou-elevage`
4. Laisser tous les paramètres par défaut
5. Cliquer **"Deploy"** ✅

Ton site sera en ligne sur : `https://aliou-elevage.vercel.app`

### Option B — Via la CLI Vercel

```bash
# Installer Vercel CLI
npm install -g vercel

# Dans le dossier du projet
vercel

# Suivre les instructions (login, project name, etc.)
# Pour la production :
vercel --prod
```

---

## 🛠 Personnalisation

Ouvre `index.html` et modifie :

| Section | Ce qu'on peut changer |
|---|---|
| `<title>` + meta description | SEO et titre du site |
| `.hero h1` | Slogan principal |
| `.animal-card` | Ajouter/modifier les animaux |
| `.contact-detail-text span` | Vrai numéro, email, adresse |
| `footer` | Liens réseaux sociaux |
| Variables CSS `:root` | Couleurs du site |

---

## 📞 Contact

**Aliou** — Éleveur d'animaux domestiques  
📍 Route de Rufisque, Dakar, Sénégal  
📞 +221 77 123 45 67  
✉️ aliou.elevage@gmail.com

---

*Site développé avec ❤️ — Fait au Sénégal 🇸🇳*
