# Urho Creative Studio — Landing Page

Landing page intégrée depuis le fichier Figma fourni pour le test technique
Digital Speak Group, en **HTML / CSS / JavaScript** (GSAP pour les animations).

## Aperçu

- **Site en ligne :** _à compléter après déploiement (GitHub Pages / Vercel / Netlify)_
- **Vidéo de présentation :** _à compléter_

## Le design

Maquette desktop 1920 × 11273 px, 11 sections : Hero, About, Boxes,
Features, Portfolio (8 projets), Our Interior, Solutions, Logos,
Testimonials, Blog (4 articles), Footer.

- **Couleurs** (extraites du Figma) : bleu `#3d5afe`, noir `#212121`,
  gris `#616161` / `#9e9e9e`, fond clair `#f5f5f5`, accents menthe `#1de9b6`
  et turquoise `#00d5cb`.
- **Polices** : Hind (titres), Open Sans (texte), Anton (logo).
- **Images** : les photos du fichier Figma (portfolio, blog, boxes) ont été
  extraites et optimisées (redimensionnées, JPEG qualité 82). Les zones grises
  de la maquette (hero, about, features, interior, solutions) sont des
  placeholders fidèles au design d'origine.

## Choix techniques

- **HTML sémantique** : `header`, `main`, `section`, `footer`, navigation
  accessible (`aria-label`, `aria-expanded`), textes alternatifs sur les images.
- **CSS** : variables CSS (`:root`) reprenant couleurs et polices du Figma,
  grille du design (conteneur 1410 px, marges 255 px sur 1920), responsive
  desktop → tablette (≤1100 px) → mobile (≤720 px) avec menu burger.
- **Animations au scroll** : GSAP + ScrollTrigger (apparition en fondu avec
  léger décalage en cascade, parallaxe douce sur les décorations du hero),
  avec repli natif `IntersectionObserver` si le CDN est injoignable, et respect
  de `prefers-reduced-motion`.
- **Micro-interactions** : hover sur boutons, cartes portfolio (titre qui
  glisse), articles, logos, liens du footer ; slider du hero animé ;
  lien de navigation actif selon la section visible.
- **Polices anti-FOUT** : `preconnect` + `preload` + `font-display: swap`
  (paramètre `display=swap` de Google Fonts).
- **Performance** : images redimensionnées et compressées, `loading="lazy"`
  sur les images sous le hero, aucun framework CSS.

## Lancer le projet

Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
npx serve .
```

## Structure

```
index.html
css/style.css
js/main.js
assets/images/   (images extraites du Figma, optimisées)
screenshots/     (captures desktop / mobile)
```

## Points à améliorer

- Remplacer les placeholders gris par les visuels définitifs quand ils seront
  fournis (hero, about, features, interior, solutions).
- Convertir les images en WebP/AVIF pour encore réduire le poids.
- Ajouter un vrai slider pour les témoignages (actuellement statique, comme
  dans la maquette).
