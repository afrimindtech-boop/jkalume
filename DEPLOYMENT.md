# 🚀 Guide de Déploiement Rapide

## Option 1: GitHub Pages (Gratuit, Recommandé)

### Étapes:

1. **Créer un repository GitHub**
```bash
cd /home/japhet-kaseya/Bureau/start-up/prompt-base
git init
git add .
git commit -m "Initial commit - Portfolio professionnel Japhet Kalume"
```

2. **Créer le repository sur GitHub**
   - Aller sur https://github.com/new
   - Nom: `portfolio` ou `japhet-kalume-portfolio`
   - Public ou Private (au choix)
   - Ne pas initialiser avec README

3. **Pousser le code**
```bash
git remote add origin https://github.com/VOTRE-USERNAME/VOTRE-REPO.git
git branch -M main
git push -u origin main
```

4. **Activer GitHub Pages**
   - Aller dans Settings > Pages
   - Source: Deploy from a branch
   - Branch: main / (root)
   - Save

5. **Accéder au site**
   - URL: `https://VOTRE-USERNAME.github.io/VOTRE-REPO/`
   - Attendre 1-2 minutes pour le déploiement

---

## Option 2: Netlify (Gratuit, Très Simple)

### Méthode 1: Drag & Drop

1. Aller sur https://app.netlify.com/drop
2. Glisser-déposer le dossier `prompt-base`
3. Site déployé en quelques secondes!
4. URL fournie: `https://random-name.netlify.app`
5. Personnaliser le nom dans Site Settings

### Méthode 2: Via Git (Recommandé)

1. **Pousser sur GitHub** (voir Option 1, étapes 1-3)

2. **Connecter à Netlify**
   - Aller sur https://app.netlify.com
   - New site from Git
   - Choisir GitHub
   - Sélectionner votre repository
   - Build settings: (laisser vide)
   - Deploy site

3. **Configuration automatique**
   - Le fichier `netlify.toml` sera utilisé automatiquement
   - Headers de sécurité configurés
   - Cache optimisé

4. **Domaine personnalisé** (optionnel)
   - Site Settings > Domain Management
   - Add custom domain

---

## Option 3: Vercel (Gratuit, Rapide)

### Étapes:

1. **Pousser sur GitHub** (voir Option 1, étapes 1-3)

2. **Importer sur Vercel**
   - Aller sur https://vercel.com/new
   - Import Git Repository
   - Sélectionner votre repository
   - Framework Preset: Other
   - Deploy

3. **Configuration**
   - Build Command: (laisser vide)
   - Output Directory: (laisser vide)
   - Install Command: (laisser vide)

4. **Domaine**
   - URL fournie: `https://votre-projet.vercel.app`
   - Personnaliser dans Project Settings

---

## Option 4: Serveur Local (Développement)

### Python (Recommandé)
```bash
cd /home/japhet-kaseya/Bureau/start-up/prompt-base
python3 -m http.server 8000
```
Accéder à: http://localhost:8000

### Node.js (avec npx)
```bash
npx serve .
```

### PHP
```bash
php -S localhost:8000
```

---

## 🔧 Personnalisation Avant Déploiement

### 1. Email de contact
Fichier: `index.html` (ligne ~365)
```html
<a href="mailto:VOTRE-EMAIL@example.com" class="contact-method">
```

### 2. Liens sociaux
Fichier: `index.html` (lignes ~370-395)
```html
<a href="https://github.com/VOTRE-USERNAME" ...>
<a href="https://linkedin.com/in/VOTRE-PROFILE" ...>
```

### 3. Projets
Fichier: `index.html` (section projects)
- Remplacer `href="#"` par vos URLs réelles
- Ajouter vos vraies images de projets
- Mettre à jour descriptions et technologies

### 4. Meta tags
Fichier: `index.html` (lignes 5-10)
```html
<meta name="description" content="VOTRE DESCRIPTION">
<meta property="og:description" content="VOTRE DESCRIPTION">
```

---

## 📊 Vérification Post-Déploiement

### 1. Test Lighthouse
- Ouvrir Chrome DevTools (F12)
- Onglet Lighthouse
- Generate report
- Vérifier scores (objectif: 95+)

### 2. Test Responsive
- Chrome DevTools > Toggle device toolbar (Ctrl+Shift+M)
- Tester: Mobile (375px), Tablet (768px), Desktop (1920px)

### 3. Test Accessibilité
- Naviguer au clavier (Tab, Enter, Esc)
- Vérifier contrastes
- Tester lecteur d'écran (optionnel)

### 4. Test Cross-Browser
- Chrome ✅
- Firefox ✅
- Safari ✅
- Edge ✅

---

## 🎯 Domaine Personnalisé (Optionnel)

### Acheter un domaine
- Namecheap: ~$10/an
- Google Domains: ~$12/an
- OVH: ~$10/an

### Configurer DNS

**Pour Netlify:**
1. Netlify: Site Settings > Domain Management
2. Add custom domain
3. Suivre instructions DNS

**Pour Vercel:**
1. Project Settings > Domains
2. Add domain
3. Configurer DNS selon instructions

**Pour GitHub Pages:**
1. Settings > Pages > Custom domain
2. Ajouter CNAME dans DNS:
   ```
   CNAME: www -> VOTRE-USERNAME.github.io
   ```

---

## 🔒 HTTPS

- **GitHub Pages**: Automatique avec domaine personnalisé
- **Netlify**: Automatique (Let's Encrypt)
- **Vercel**: Automatique (Let's Encrypt)

---

## 📈 Analytics (Optionnel)

### Google Analytics
1. Créer compte: https://analytics.google.com
2. Obtenir tracking ID
3. Ajouter dans `<head>` de `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Plausible (Alternative privacy-friendly)
1. Créer compte: https://plausible.io
2. Ajouter script dans `<head>`

---

## ✅ Checklist Finale

- [ ] Code personnalisé (email, liens, projets)
- [ ] Git repository créé
- [ ] Code poussé sur GitHub
- [ ] Site déployé (GitHub Pages / Netlify / Vercel)
- [ ] URL fonctionnelle
- [ ] Test responsive OK
- [ ] Test Lighthouse OK (scores 95+)
- [ ] Test accessibilité OK
- [ ] Domaine personnalisé configuré (optionnel)
- [ ] HTTPS activé
- [ ] Analytics configuré (optionnel)

---

## 🆘 Dépannage

### Problème: Site ne se charge pas
- Vérifier que `index.html` est à la racine
- Vérifier les chemins des fichiers CSS/JS
- Vérifier la console pour erreurs

### Problème: Styles ne s'appliquent pas
- Vérifier le chemin dans `<link rel="stylesheet" href="style.css">`
- Vider le cache du navigateur (Ctrl+Shift+R)

### Problème: JavaScript ne fonctionne pas
- Vérifier la console pour erreurs
- Vérifier le chemin dans `<script src="script.js">`

### Problème: Formulaire ne fonctionne pas
- Normal! Intégrer un backend (Netlify Forms, Formspree, etc.)

---

## 📞 Support

Pour toute question, consulter:
- README.md
- CHECKLIST.md
- Documentation des plateformes

**Bon déploiement! 🚀**
