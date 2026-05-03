# PROMPT — Portfolio UI/UX Armand Legros
# À coller dans CLAUDE.md à la racine du projet VS Code

---

## Contexte projet

Tu travailles sur le **portfolio personnel d'Armand Legros**, UI/UX designer indépendant, co-fondateur de Combo (studio web, Angers).

Objectif du portfolio :
- Décrocher une **alternance** ou un **CDI** dans une agence ou un grand compte
- Cible : directeurs artistiques, responsables recrutement, leads design
- Profil : mid-level, 3-5 ans, généraliste UI avec touches UX et SEO/GEO

---

## Identité visuelle

| Élément        | Valeur        |
|----------------|---------------|
| Violet principal | `#6812F3`   |
| Rose accent    | `#E583D5`     |
| Fond clair     | `#F0F7FF`     |
| Dark           | `#1A1A2E`     |
| Typo display   | Chillax       |
| Typo body      | Plein Variable |
| Typo accent    | Syne          |

---

## Stack technique autorisée

- Figma (maquettes)
- Framer / Webflow / WordPress (intégration)
- HTML / CSS / JS vanilla ou React si nécessaire
- Pas de framework CSS imposé — privilégier la qualité du rendu

---

## Architecture du site — PAGES

```
Accueil (/)
Projets (/projets)
  └── Cas étude 01 — Featured (/projets/[slug])
  └── Cas étude 02
  └── Cas étude 03
  └── Cas 04-06 — grille compacte
Télécharger mon CV → lien direct PDF
Contact (/contact)
```

---

## Structure de la page ACCUEIL — sections dans l'ordre

### 01 — HERO
**Titre H1 :** Des interfaces prêtes à intégrer.

**Sous-titre :**
Des interfaces prêtes à intégrer, conçues pour plaire à tes utilisateurs — et visibles sur les moteurs de recherche et IA sur lesquels ils les trouveront.
SEO et GEO pensés dès la conception, pas rattrapés après.
Formé sur de vrais projets clients — Figma, Framer, Webflow, WordPress.
Disponible dès septembre pour rejoindre ton équipe.

**CTAs :**
- Primaire → "Voir les projets"
- Secondaire → "Disponible en septembre — parlons-en"

**Micro-interaction :** Scramble text sur le H1 au chargement (lettres qui se décodent)

---

### 02 — CE QUE TU GAGNES
**Titre H2 :** Ce que tu gagnes. Concrètement.

**3 cartes — format PAS (Problème → Agitation → Solution) :**

**Carte 1 — Rapidité**
Titre : Livré avant la deadline.
Copy : Les allers-retours avec le dev, ça coûte du temps. Et du temps, une équipe n'en a jamais trop. Des fichiers Figma structurés, nommés, prêts à intégrer. Zéro retouche. Zéro relance. L'équipe avance.

**Carte 2 — Visibilité**
Titre : Premier sur Google. Dès le lancement.
Copy : Un site beau que personne ne trouve, ça ne sert personne. SEO et GEO intégrés dès le premier écran — pas rattrapés après. Un client positionné premier sur sa requête locale. Pas par chance. Par conception.

**Carte 3 — Satisfaction**
Titre : Des utilisateurs qui restent.
Copy : Moins de friction sur une interface, ça se ressent. Plus d'engagement, moins d'abandon, plus de retours positifs. Ce que ça donne côté business → des clients satisfaits qui recommandent. Pas des utilisateurs perdus qui ferment l'onglet.

**Micro-interaction :** Chiffres qui comptent au scroll (ex: "6 projets clients", "3 outils maîtrisés")

---

### 03 — SÉLECTION DE PROJETS
**Titre H2 :** Le travail parle mieux que tout le reste.

**Sous-titre :** Des projets réels, avec de vrais enjeux. Clique pour voir les décisions derrière chaque interface.

**Format cards projets :**
- Visuel fort (mockup device)
- Nom client + secteur
- Problème de départ (1 phrase)
- Ce qui a été fait (2-3 points max)
- Résultat mesurable si disponible

**CTA bas de section :** "Voir tous les projets →"

**Micro-interaction :** Preview au hover — fenêtre animée qui s'ouvre sur un aperçu du site

---

### 04 — PRÉSENTATION
**Titre H2 :** Un designer formé sur le terrain.

**Copy :**
Co-fondateur d'un studio web en activité. Habitué à travailler avec de vraies contraintes — clients exigeants, délais serrés, budgets définis.
Ce que ça apporte à une équipe : quelqu'un qui comprend les enjeux business derrière chaque écran, pas juste l'esthétique.

**Format :** Photo réelle d'Armand + texte côte à côte

---

### 05 — PARCOURS
**Titre H2 :** Le chemin qui m'a formé.

**Format :** Timeline verticale ou horizontale, animée au scroll

**Étapes (dates à compléter par Armand) :**
- [Année] — Formation UI/UX → Figma, typographie, grilles, accessibilité
- [Année] — Co-fondation de Combo, studio web Angers → Premiers projets clients, premières contraintes réelles
- [Année] — Projets clients en autonomie → Interfaces, sites, identités livrées à de vraies personnes
- Aujourd'hui — Disponible en alternance → Opérationnel dès le premier jour

**Micro-interaction :** Trait qui se dessine entre les points au scroll (SVG path animation)

---

### 06 — COMPÉTENCES & OUTILS
**Titre H2 :** Opérationnel sur ta stack dès le premier jour.

**Groupes :**
- Design → Figma · Illustrator · Photoshop
- Intégration & prototypage → Framer · Webflow · WordPress
- Méthodes → Design system · Composants · Handoff dev · Wireframing · Prototypage haute-fidélité
- SEO/GEO → Optimisation moteurs de recherche + IA génératives dès la conception

**Micro-interaction :** Barres de progression animées au scroll — chaque outil apparaît avec sa barre qui se remplit jusqu'au niveau de maîtrise

---

### 07 — TÉMOIGNAGES
**Titre H2 :** Ce que ça donne en vrai.

**Format par témoignage :**
> [Citation directe — 2-3 phrases max, authentique]
**Prénom Nom** — Poste, Entreprise

**Note :** Minimum 2 témoignages. Si non disponibles, remplacer par une section résultats chiffrés.

---

### 08 — CONTACT RAPIDE
**Titre H2 :** Une opportunité à discuter ?

**Sous-texte :** Réponse sous 24h. Toujours.

**CTAs :**
- Primaire → "Envoyer un email"
- Secondaire → "LinkedIn"
- Tertiaire → "Télécharger mon CV"

---

## Règles de copywriting — À RESPECTER ABSOLUMENT

### Ce qu'on fait
- Tutoiement systématique — "ton équipe", "ta stack", jamais "votre"
- Phrases courtes. Très courtes. Une idée par phrase.
- Commencer par la conclusion (anti-hook) — le lecteur continue pour comprendre pourquoi
- Chiffres précis — jamais "beaucoup de projets" mais "6 projets clients"
- Parler des bénéfices apportés, jamais de soi
- Chaque section doit avoir un CTA implicite ou explicite

### Ce qu'on ne fait jamais
- "innovant", "performant", "efficace" → trio banni
- "Dans un monde où..."
- "N'hésitez pas à nous contacter"
- "Nous vous accompagnons dans..."
- Tout adjectif vague à la place d'un chiffre ou d'un fait
- Le mot "durable"
- "Agence" seul → toujours "studio" ou "Studio Combo"

### Test oral
Avant de valider un texte : est-ce que ça sonne à voix haute dans un bar ?
Si non → réécrire.

---

## Règles UX/UI — À RESPECTER ABSOLUMENT

- Accessibilité WCAG AA minimum — contraste 4.5:1, focus visible, alt text
- Mobile-first — tous les composants pensés mobile d'abord
- Touch targets minimum 44×44px
- Hiérarchie typographique stricte H1 → H2 → H3, jamais de saut de niveau
- Animations : durée 150-300ms, jamais décorative seule, respecter prefers-reduced-motion
- Lazy loading sur tous les visuels hors Hero
- Pas d'emoji comme icônes — SVG uniquement
- Espaces blancs généreux entre les blocs
- Chaque page charge en < 3 secondes

---

## Micro-interactions — Récapitulatif par section

| Section | Interaction |
|---|---|
| Hero | Scramble text sur le H1 au chargement |
| Ce que tu gagnes | Chiffres qui comptent au scroll |
| Projets | Preview au hover (fenêtre animée) |
| Projets | Filtre par type (toggle animé) |
| Parcours | Trait SVG qui se dessine au scroll |
| Compétences | Barres de progression animées au scroll |

---

## SEO/GEO — Balises à intégrer

**Meta title :**
UI Designer Alternance Angers — Figma, Framer, Webflow, SEO/GEO | Portfolio Armand Legros

**Meta description (155 caractères) :**
Designer UI formé sur projets clients réels. Interfaces intégrables, pensées SEO & GEO dès la conception. Disponible en alternance dès septembre — Angers.

**Schema JSON-LD (à insérer dans `<head>`) :**
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Armand Legros",
  "jobTitle": "UI Designer",
  "description": "UI designer disponible en alternance dès septembre. Spécialisé en Figma, Framer, Webflow et WordPress. SEO et GEO intégrés dès la conception.",
  "url": "https://[ton-domaine].fr",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Angers",
    "addressRegion": "Pays de la Loire",
    "addressCountry": "FR"
  },
  "knowsAbout": [
    "UI Design", "UX Design", "Figma", "Framer",
    "Webflow", "WordPress", "SEO", "GEO", "Design System"
  ],
  "sameAs": [
    "https://linkedin.com/in/[ton-profil]",
    "https://www.behance.net/[ton-profil]"
  ]
}
```

---

## Ce que tu dois compléter avant de coder

- [ ] Dates exactes du parcours
- [ ] Citations témoignages (nom + poste + entreprise)
- [ ] Slugs des projets (nom client + secteur + résultat)
- [ ] URL du domaine final
- [ ] Lien LinkedIn et Behance
- [ ] Photo réelle d'Armand (format carré recommandé)
- [ ] CV PDF final à jour
- [ ] Mockups des projets (device frames)
