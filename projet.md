# Portfolio Armand Legros — Contexte projet

## Qui
Armand Legros, UI/UX designer indépendant, co-fondateur de Combo (studio web, Angers).
Objectif : décrocher une alternance ou un CDI dans une agence ou un grand compte.
Cible : directeurs artistiques, responsables recrutement, leads design.
Profil : mid-level, 3-5 ans, généraliste UI avec touches UX et SEO/GEO.

---

## Stack technique
- HTML / CSS / JS vanilla
- Pas de framework CSS
- Fonts : Albert Sans via Google Fonts
- Figma pour les maquettes (référence : `References/Home-portfolio.pdf`)

---

## Fichiers

```
Portfoliow/
├── index.html              Page d'accueil — sections 1 à 7 (renommé depuis hero.html)
├── projets.html            Page projets — grille 18 projets + filtres par catégorie
├── projet.html             Gabarit page projet individuelle (placeholder)
├── style.css               Styles globaux — variables, reset, composants
├── projet.md               Ce fichier — contexte et suivi
├── Asset/
│   ├── Inactif.svg         Case à gratter — état fermé (blob bleu texturé)
│   └── Actif.svg           Case à gratter — état révélé (étoiles + Figma + texte)
└── References/
    ├── Home-portfolio.pdf                     Maquette Figma complète
    ├── index.html                             Référence navigation dark theme
    ├── projets.html                           Référence page projets dark theme
    ├── Background.png                         Référence texture grain hero
    ├── Section 2.png                          Référence S2 (cartes + arcs)
    ├── section 3.png                          Référence S3 (carousel projets)
    └── Capture d'écran 2026-05-02 145047.png  Référence S4 (jeu à gratter)
```

---

## Design tokens — vérité unique dans style.css

| Token CSS          | Valeur                    | Usage                          |
|--------------------|---------------------------|--------------------------------|
| `--c-bg-start`     | `#EEF5FE`                 | Gradient hero haut             |
| `--c-bg-end`       | `#F3EBFA`                 | Gradient hero bas              |
| `--c-h1-a`         | `#E481D4`                 | Gradient titres gauche (rose)  |
| `--c-h1-b`         | `#6812F3`                 | Gradient titres droite (violet)|
| `--c-body`         | `#1C4F82`                 | Texte paragraphes              |
| `--c-cta-1`        | `#E481D4`                 | CTA primaire background        |
| `--c-cta-2`        | `#6812F3`                 | CTA secondaire + illustrations |
| `--c-stroke`       | `#FAF7FD`                 | Outline externe CTAs / illus   |
| `--c-nav-bg`       | `#C0D9F2`                 | Fond navbar                    |
| `--c-nav-active`   | `#F5FAFF`                 | Fond item nav actif            |
| `--c-nav-text`     | `#4893FC`                 | Texte navigation               |
| `--c-white`        | `#ffffff`                 | Blanc pur                      |
| `--f`              | `Albert Sans, sans-serif` | Fonte unique                   |

---

## Typographie

| Élément        | Font        | Weight | Figma ref  | HTML clamp                       | Line-height |
|----------------|-------------|--------|------------|----------------------------------|-------------|
| H1 Hero        | Albert Sans | 600    | 96px/1920  | `clamp(2.25rem, 6vw, 6rem)`      | 1.08        |
| H2 Sections    | Albert Sans | 600    | —          | `clamp(2rem, 4.5vw, 4rem)`       | 1.08        |
| Body / Lead    | Albert Sans | 400    | 24px/1920  | `clamp(1rem, 1.25vw, 1.5rem)`    | 1.3         |
| Nav            | Albert Sans | 400    | —          | `0.9375rem`                      | —           |
| Tags / Labels  | Albert Sans | 600    | —          | `0.6875rem – 0.75rem`            | —           |

---

## Breakpoints

| Nom      | Valeur  |
|----------|---------|
| Mobile   | 375px   |
| Tablette | 768px   |
| Desktop  | 1024px  |
| Large    | 1280px  |
| XL/Figma | 1920px  |

---

## Règles UX non négociables
- Mobile-first — tout composant pensé 375px d'abord
- Touch targets minimum 44×44px
- Contraste WCAG AA sur tous les textes
- Focus visible sur tous les éléments interactifs
- `prefers-reduced-motion` respecté sur toutes les animations
- Pas d'emoji — SVG uniquement pour les icônes
- Pas de `box-shadow` sur les CTAs — `outline` uniquement

---

## Règles copy (tutoiement systématique)
- Phrases courtes. Une idée par phrase.
- Chiffres précis plutôt qu'adjectifs vagues
- Mots bannis : "innovant", "performant", "efficace", "durable", "agence" seul

---

## Sections — statut

| #  | Section                     | Fichier          | Statut            |
|----|-----------------------------|------------------|-------------------|
| 1  | Hero                        | `index.html`     | ✅ En validation   |
| 2  | Ce que tu gagnes            | `index.html`     | ✅ En validation   |
| 3  | Sélection de projets        | `index.html`     | ✅ En validation   |
| 4  | Jeu à gratter / Compétences | `index.html`     | ✅ En validation   |
| 5  | Mon design a un job (roue)  | `index.html`     | ✅ En validation   |
| 6  | Parcours (plateau de jeu)   | `index.html`     | ✅ En validation   |
| 7  | Témoignages                 | —                | ⏳ À faire         |
| 8  | Contact                     | `index.html`     | ✅ En validation   |
| —  | Page projets complète       | `projets.html`   | ✅ En validation   |

---

## Détail des sections validées

### S1 — Hero
- H1 gradient rose→bleu avec effet scramble JS au chargement (bail `prefers-reduced-motion`)
- 4 placeholders illustrations aux coins (`.illustration`) — masqués mobile, visibles ≥ 1024px, animation `float` 3s + rotation −6°
- Copy : disponibilité septembre + accroche SEO/IA
- CTAs : "Voir les projets" (rose) + "Télécharger le CV" (bleu)

### S2 — Ce que tu gagnes
- 3 cartes bleues (`--c-cta-2`) inclinées : gauche +5°, centre 0°, droite −5°
- Pin rose 32px centré sur le bord haut de chaque carte, outline 5px blanc
- **Arcs SVG entre cartes** : double trait cubic bezier `M 0 8 C 24 44 56 44 80 8` — fond blanc 8px + ligne rose 3.5px
- Entrée par `IntersectionObserver` avec délai échelonné 0 / 120 / 240ms
- Mobile : colonne + dot connecteur rose · Desktop : ligne + arc SVG

### S3 — Sélection de projets
- Carousel horizontal scroll-snap — 4 cartes projet
- Chaque carte : zone mockup (2 rectangles bleus superposés placeholder), tags pills roses, titre, corps, logo placeholder
- `scrollbar-width: none` — barre masquée sur tous navigateurs
- Contenu placeholder à remplacer par vrais mockups

### S4 — Jeu à gratter / Compétences
- Titre H2 gradient + pill rose "À vos pièces !"
- **Grille 5+6+5 = 16 cases** — honeycomb naturel : la ligne de 6 étant plus large, le centrage CSS place automatiquement les 5 cases des lignes 1 et 3 entre les 6 cases de la ligne 2 (aucun `translateX`)
- **Mécanique canvas** : `Inactif.svg` dessiné sur canvas via `drawImage` · efface en `destination-out` · seuil révélation 65% pixels transparents · contrôle tous les 6 coups
- Fallback canvas tainté (file://) : révèle après 28 coups
- **Curseur pièce** : data URI SVG doré `#F7C426` inline dans CSS, hotspot 16 16
- Clavier : Entrée / Espace → révélation immédiate (accessibilité)
- `prefers-reduced-motion` → toutes les cases révélées sans animation
- 16 compétences : UI Design, UX Research, Figma, Design System, Prototypage, Wireframing, User Testing, Mobile UI, Web Design, SEO/GEO, Branding, Typographie, Motion Design, Accessibilité, HTML/CSS, No-code

---

## Composants partagés (réutilisables)

| Composant       | Classe CSS          | Utilisé dans        |
|-----------------|---------------------|---------------------|
| Bouton primaire | `.btn.btn--primary`  | S1, S2, S3          |
| Bouton secondaire | `.btn.btn--secondary` | S1, S2, S3        |
| H2 gradient     | `.gains__h2-visual` / `.projets__h2-visual` / `.gratter__h2-visual` | S2, S3, S4 |
| Tag pill        | `.projet-tag`       | S3                  |
| Arc connecteur  | `.gains__connector` | S2                  |

### S7 — Contact
- Layout 2 colonnes `2fr 3fr` sur desktop (≥1024px), colonne mobile
- **Gauche** : tag pill rose + H2 gradient + infos contact (email + tel avec icône checkmark rose SVG) + photo `IMG_5422.jpg` (`object-position: center 20%` pour cadrer le visage)
- **Droite** : carte blanche `border-radius: 28px` + `outline: 5px stroke` + border bleu subtil — champs Nom/Prénom (2 colonnes), Email, Téléphone, Besoin (textarea)
- Bouton "Envoyer" gradient rose→bleu pleine largeur
- JS : feedback visuel "Message envoyé !" au submit (validation email native, pas de backend)
- À connecter à Formspree / Netlify Forms pour la prod
- **À remplir** : numéro de téléphone (remplacer le placeholder `[Ton numéro]`)

### S6 — Parcours (Plateau de jeu)
- Titre H2 gradient 2 lignes — même taille que les autres sections (`clamp(2rem, 4.5vw, 4rem)`) — `.roue__inner` et `.parcours__inner` à `max-width: 1100px` pour que le titre tienne
- **Chemin S-shape** : SVG `viewBox 0 0 900 600` avec `preserveAspectRatio="none"` — path `M 90 75 L 810 75 L 810 300 L 90 300 L 90 525` — double trait blanc épais + tirets roses
- **5 cases** positionnées en absolu (% exacts correspondant aux coordonnées SVG) — desktop S-shape, mobile timeline verticale flex
- **Pion étoile** rose centré sur étape 5, animation `float-pion` (translateY sans rotate)
- Entrée animée par `IntersectionObserver` avec délai 160ms par étape
- **Modale individuelle** : réutilise `roue-card` — illustration bleue, tag méta, titre, description
- **CV classique** (bypass) : liste ordonnée avec numéros roses, libellé, méta italique, corps
- Focus rendu au déclencheur à la fermeture de la modale

### S5 — Mon design a un job (Roue de la Fortune)
- Titre H2 gradient 2 lignes — `clamp(1.75rem, 3.2vw, 2.75rem)` — `<br>` forcé après le `:`
- **Roue SVG** 7 segments générés dynamiquement — palette 3 couleurs (rose / bleu clair / bleu foncé) pour alternance parfaite sur nombre impair
- Spin JS : rotation accumulée + delta trigonométrique, 2.2s `cubic-bezier(0.17,0.67,0.12,0.99)`, `transformOrigin 200px 200px` sur viewport SVG (pas fill-box)
- **Modale individuelle** : illustration 2:1, tag pill rose, titre gradient, texte body
- **Modale "tout afficher"** : grille responsive 1→2→3→4 cols, panel `min(95vw, 1200px)`, même ratio 2:1 pour toutes les images
- Bypass bouton "Je suis pressé" — outlined bleu sous la roue
- `prefers-reduced-motion` : spin désactivé, modale ouverte directement
- Focus trap Tab/Shift+Tab + fermeture Escape + scroll lock body

---

## Additions DA — intégrées

| Élément                    | Fichier          | Détail                                                                 |
|----------------------------|------------------|------------------------------------------------------------------------|
| Grain hero                 | `style.css`      | `::before` SVG feTurbulence 0.65 / opacity 0.06 — statique, no motion |
| Photo contact              | `style.css`      | `flex: 1; height: auto` — s'aligne sur hauteur du formulaire           |
| Navigation croisée         | `index.html`     | Liens "Projets" et CTAs "Voir les projets" → `projets.html`            |
| Page projets               | `projets.html`   | Grille 3 col, filtres DA (rose/bleu), cards identiques à S3 index      |
| Pills filtres              | `projets.html`   | `background: white` — lisibles au scroll sans bandeau                  |

---

## À compléter par Armand avant intégration finale

- [ ] Illustrations réelles pour les 4 coins du Hero (remplace les rectangles bleus)
- [ ] Mockups projets réels pour les cartes S3 (device frames avec captures d'écran)
- [ ] Titres et descriptions projets S3 (remplace le contenu placeholder)
- [ ] Logos clients pour le pied de chaque carte projet S3
- [ ] SVGs `Actif.svg` spécifiques par compétence S4 (optionnel — le SVG générique fonctionne)
- [ ] Photo réelle (format carré recommandé) — pour S5 Présentation
- [ ] Dates exactes du parcours — pour S6
- [ ] Citations témoignages (nom + poste + entreprise) — pour S7
- [ ] CV PDF final à jour — lien dans CTA "Télécharger le CV"
- [ ] URL du domaine final
- [ ] Lien LinkedIn et Behance (nav + footer)
