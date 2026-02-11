# Portfolio Alexandre Guiguet - BTS SIO SLAM

## 📋 Description

Portfolio professionnel créé dans le cadre du BTS SIO option SLAM. Ce site présente mon parcours, mes compétences en développement d'applications, mes projets et ma veille technologique.

## 🚀 Installation

### Prérequis
- Un navigateur web moderne (Chrome, Firefox, Safari, Edge)
- Visual Studio Code (recommandé)
- Extension Live Server pour VS Code (optionnel mais recommandé)

### Étapes d'installation

1. **Télécharger les fichiers**
   - Créez un dossier pour votre portfolio (par exemple : `portfolio-alexandre-guiguet`)
   - Placez tous les fichiers dans ce dossier

2. **Structure des fichiers**
   ```
   portfolio-alexandre-guiguet/
   ├── index.html
   ├── styles.css
   ├── script.js
   ├── README.md
   ├── CV_Alexandre_Guiguet.pdf
   └── photo-profil.jpg
   ```

3. **Ajouter votre photo de profil**
   - Renommez votre photo en `photo-profil.jpg`
   - Placez-la dans le dossier principal
   - Format recommandé : JPG ou PNG, carré (500x500px minimum)

4. **Ajouter votre CV**
   - Placez votre CV PDF dans le dossier
   - Assurez-vous qu'il s'appelle `CV_Alexandre_Guiguet.pdf`

## 🖥️ Utilisation

### Méthode 1 : Avec Live Server (Recommandé)

1. Ouvrez VS Code
2. Ouvrez le dossier du portfolio
3. Installez l'extension "Live Server" si ce n'est pas déjà fait
4. Faites un clic droit sur `index.html`
5. Sélectionnez "Open with Live Server"
6. Le site s'ouvrira automatiquement dans votre navigateur

### Méthode 2 : Ouverture directe

1. Naviguez jusqu'au dossier du portfolio
2. Double-cliquez sur `index.html`
3. Le site s'ouvrira dans votre navigateur par défaut

## 📝 Personnalisation

### Modifier les informations personnelles

Ouvrez `index.html` et modifiez :

- **Informations de contact** (lignes ~45-50)
- **Texte de présentation** (section "À propos", lignes ~55-75)
- **Parcours professionnel** (section "Timeline", lignes ~85-140)
- **Projets** (section "Projets", lignes ~200-280)

### Modifier les couleurs

Ouvrez `styles.css` et modifiez les variables CSS au début du fichier :

```css
:root {
    --primary-color: #2563eb;      /* Couleur principale */
    --secondary-color: #1e40af;    /* Couleur secondaire */
    --accent-color: #3b82f6;       /* Couleur d'accentuation */
    /* ... autres couleurs ... */
}
```

### Ajouter des projets

Dans `index.html`, trouvez la section "Projets" et ajoutez :

```html
<div class="project-card">
    <div class="project-icon">🎯</div>
    <h3>Nom du projet</h3>
    <p class="project-tech">Technologies utilisées</p>
    <p>Description du projet</p>
    <span class="project-status">En cours</span>
</div>
```

## 🔧 Fonctionnalités

- ✅ Design responsive (mobile, tablette, desktop)
- ✅ Navigation fluide avec menu hamburger sur mobile
- ✅ Animations au scroll
- ✅ Formulaire de contact fonctionnel (simulation)
- ✅ Téléchargement du CV
- ✅ Sections : Accueil, À propos, Parcours, Formation, Compétences, Projets, Métiers visés, Veille, Contact

## 📱 Sections du portfolio

1. **Accueil** : En-tête avec photo, titre, coordonnées
2. **À propos** : Présentation personnelle et points forts
3. **Parcours** : Historique du parcours avec timeline
4. **Formation actuelle** : Description du BTS SIO SLAM
5. **Compétences** : Technologies et outils maîtrisés
6. **Projets** : Projets de développement en cours et à venir
7. **Métiers visés** : Objectifs professionnels avec cartes heuristiques
8. **Veille** : Thèmes de veille technologique
9. **Contact** : Formulaire et informations de contact

## 🌐 Mise en ligne

### Option 1 : GitHub Pages (Gratuit)

1. Créez un compte sur [GitHub](https://github.com)
2. Créez un nouveau repository nommé `username.github.io` (remplacez username par votre nom d'utilisateur)
3. Uploadez tous les fichiers
4. Activez GitHub Pages dans les paramètres
5. Votre site sera accessible à `https://username.github.io`

### Option 2 : Netlify (Gratuit)

1. Créez un compte sur [Netlify](https://www.netlify.com)
2. Glissez-déposez votre dossier sur Netlify
3. Votre site sera automatiquement déployé
4. Vous recevrez une URL (que vous pouvez personnaliser)

### Option 3 : Vercel (Gratuit)

1. Créez un compte sur [Vercel](https://vercel.com)
2. Importez votre projet
3. Déploiement automatique

## 📄 Fichiers inclus

- `index.html` : Structure HTML du portfolio
- `styles.css` : Styles CSS avec design moderne et responsive
- `script.js` : Interactions JavaScript (navigation, formulaire, animations)
- `README.md` : Documentation et instructions
- `CV_Alexandre_Guiguet.pdf` : CV téléchargeable (à ajouter)
- `photo-profil.jpg` : Photo de profil (à ajouter)

## 🎨 Technologies utilisées

- HTML5
- CSS3 (avec variables CSS et Flexbox/Grid)
- JavaScript (ES6+)
- Design responsive
- Animations CSS

## 📞 Support

Pour toute question ou problème :
- Email : alexandre.guiguet151@gmail.com
- Téléphone : 06 56 82 62 75

## 📋 Checklist avant rendu

- [ ] Photo de profil ajoutée (`photo-profil.jpg`)
- [ ] CV PDF ajouté (`CV_Alexandre_Guiguet.pdf`)
- [ ] Informations personnelles vérifiées
- [ ] Tous les liens fonctionnent
- [ ] Le site est responsive (testé sur mobile)
- [ ] Le formulaire de contact fonctionne
- [ ] Aucune erreur dans la console du navigateur
- [ ] Le site est hébergé en ligne
- [ ] Le lien du portfolio est partagé

## 🚀 Améliorations futures possibles

- Intégration d'un backend pour le formulaire de contact (Node.js, PHP, etc.)
- Ajout d'un blog technique
- Section portfolio avec galerie d'images de projets
- Intégration de Google Analytics
- Mode sombre/clair
- Multilingue (FR/EN)
- Certificats et formations affichés
- Témoignages clients/collègues

## 📝 Notes importantes

### Pour le formulaire de contact

Le formulaire est actuellement en mode simulation. Pour le rendre fonctionnel en production, vous pouvez :

1. **Utiliser EmailJS** (gratuit) : https://www.emailjs.com/
2. **Créer un backend PHP** simple
3. **Utiliser Formspree** (gratuit) : https://formspree.io/
4. **Utiliser Netlify Forms** si hébergé sur Netlify

### Pour les cartes heuristiques

Créez vos cartes heuristiques avec des outils comme :
- MindMeister
- XMind
- Coggle
- Draw.io

Exportez-les en HTML ou créez une page dédiée.

## 📜 Licence

Ce portfolio est créé à des fins éducatives dans le cadre du BTS SIO.

---

**Alexandre Guiguet** - Étudiant en BTS SIO option SLAM
Portfolio créé en 2025
