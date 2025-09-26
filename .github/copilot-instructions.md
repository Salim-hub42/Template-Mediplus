# Copilot Instructions - Template Mediplus

## Architecture du Projet

Ce projet est un template de site web médical statique utilisant HTML/CSS vanilla avec une structure d'assets organisée par type et fonction.

## Structure des Fichiers

- `index.html` - Page principale avec header complet mais body vide (à développer)
- `styles.css` - Fichier CSS principal (actuellement vide)
- `assets/images/` - Organisation hiérarchique des assets visuels
  - `icons/` - Icônes médicales et UI (sang, cœur, dent, œil, oreille, etc.)
  - Images principales (bannières, logos, illustrations médicales)

## Conventions Spécifiques au Projet

### Navigation et Structure HTML
- **Double navigation** : nav principale (`nav > ul`) + sous-navigation (`.sous-nav > .liens`)
- **Header complexe** : Info contact (`.tel-mail`) + logo + navigation + CTA button
- **Liens anchor** : Utilise des liens internes (#About, #doctors, #services, etc.)

### Système d'Assets
- **Convention de nommage** : 
  - `bannière-*.png` pour les bannières responsive
  - `img-*.png` pour les illustrations générales
  - `icon-*.png` dans `/icons/` pour les éléments UI
  - Icônes médicales nommées par partie du corps (`coeur.png`, `dent.png`, `oeil.png`)

### Patterns Responsive
- **Breakpoints définis** :
  - Mobile : jusqu'à 468px
  - Tablette : 469px à 768px
  - Desktop : 769px et plus
- Assets multiples pour différents breakpoints :
  - `bannière.png` (desktop)
  - `bannière-tablette.png` (tablet)
  - `img-mobil*.png` (mobile)

## Points d'Attention pour le Développement

### Cohérence Thématique
- **Domaine médical** : Maintenir le vocabulaire et l'imagerie médicale
- **Couleurs** : Probablement bleu/blanc/vert (couleurs médicales standards)
- **Iconographie** : Utiliser les icônes médicales existantes avant d'en ajouter

### Structure à Compléter
- **Body vide** : Le contenu principal doit être développé en sections
- **CSS manquant** : `styles.css` est vide, toute la stylisation reste à faire
- **Sections suggérées** : Services, Équipe médicale, À propos, Contact, Témoignages
- **Formulaires** : Prévoir des formulaires de contact/rendez-vous intégrés

### Bonnes Pratiques
- **Accessibilité** : Maintenir les `alt` descriptifs pour les images médicales
- **SEO** : Ajouter meta descriptions, titres H1-H6 appropriés
- **Performance** : Optimiser les images (nombreux assets PNG)

## Exemples de Code Patterns

### Structure de section typique
```html
<section id="services" class="medical-section">
    <div class="container">
        <h2>Nos Services</h2>
        <div class="services-grid">
            <!-- Utiliser les icônes existantes -->
        </div>
    </div>
</section>
```

### Utilisation d'assets
```html
<!-- Pour les icônes médicales -->
<img src="assets/images/icons/coeur.png" alt="Cardiologie">

<!-- Pour les bannières responsive -->
<picture>
    <source media="(max-width: 768px)" srcset="assets/images/bannière-tablette.png">
    <img src="assets/images/bannière.png" alt="Bannière Mediplus">
</picture>
```

### Structure CSS responsive
```css
/* Mobile first - jusqu'à 468px */
.container { width: 100%; padding: 0 20px; }

/* Tablette - 469px à 768px */
@media (min-width: 469px) and (max-width: 768px) {
    .container { max-width: 720px; }
}

/* Desktop - 769px et plus */
@media (min-width: 769px) {
    .container { max-width: 1200px; margin: 0 auto; }
}
```

### Formulaires médicaux
```html
<!-- Formulaire de contact/rendez-vous -->
<form class="medical-form">
    <div class="form-group">
        <label for="specialty">Spécialité</label>
        <select id="specialty" required>
            <option value="cardiologie">Cardiologie</option>
            <option value="dentaire">Dentaire</option>
            <!-- Utiliser les icônes médicales existantes -->
        </select>
    </div>
</form>
```

## Workflow de Développement

1. **CSS First** : Commencer par structurer `styles.css` avec un système de grille/layout
2. **Section par section** : Développer le body par blocs fonctionnels
3. **Mobile-first** : Utiliser les assets mobile/tablette pour le responsive
4. **Test cross-device** : Vérifier avec les différentes résolutions d'assets

## Breakpoints et Media Queries

```css
/* Structure recommandée pour les media queries */
/* Mobile : Base styles (jusqu'à 468px) */

@media (min-width: 469px) and (max-width: 768px) {
    /* Tablette : 469px à 768px */
}

@media (min-width: 769px) {
    /* Desktop : 769px et plus */
}
```

Cette base de code privilégie la simplicité et la maintenabilité pour un site médical professionnel.