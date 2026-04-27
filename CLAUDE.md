# CLAUDE.md — Étude Luciani

## Projet

Site vitrine pour l'Étude Luciani, cabinet d'avocats à Dudelange,
Grand-Duché de Luxembourg. Maître Tom Luciani, Barreau de Luxembourg
depuis 2007. Produit par Yamen Global via le workflow YOR.

## Stack

- TanStack Start v1.167 + Nitro preset Vercel
- React 19 + TypeScript
- Tailwind CSS v4 (`@import "tailwindcss"` — PAS de tailwind.config.js)
- Lucide-React (icônes)
- Bun (package manager)
- Déploiement : Vercel (https://luciani-demo-h88d.vercel.app)
- Repo : https://github.com/max-bit16/luciani-demo.git

## Architecture fichiers

```
src/
  routes/
    __root.tsx        ← head() SEO, layout racine, lang="fr"
  components/
    site/
      Nav.tsx         ← header sticky, scroll-spy, pill animée gold
      Hero.tsx        ← split-word H1, Ken Burns, parallax, séquence entrée
      Marquee.tsx     ← strip décoratif warm stone, 30s loop
      Stats.tsx       ← fond navy #0B1829, chiffres gold, useCounter
      Domaines.tsx    ← 4 cards, tilt 3D, stagger, bordure gauche gold
      Profil.tsx      ← 2 colonnes, reveal-left image
      Approche.tsx    ← 2 colonnes, 3 blocs stagger, reveal-right image
      Testimonials.tsx← carrousel 5 avis, crossfade, dots pill
      Contact.tsx     ← 3 cards info, warm glow cursor, magnétique
      Footer.tsx      ← fond noir, trait gold
    ScrollProgress.tsx← barre 2px noire, rAF scaleX
  hooks/
    useReveal.ts      ← IntersectionObserver, .reveal/.reveal-left/.reveal-right
    useCounter.ts     ← easeOutExpo 1800ms, pulse final
    useIsTouch.ts     ← désactive tilt/magnétique sur mobile
  styles.css          ← Tailwind v4, @font-face local, classes reveal/clip
public/
  fonts/              ← Cormorant Garamond 300, Inter 400/500 (woff2 local)
  images/
    luxembourg-hero-mobile.jpg ← photo mobile hero (Lovable upload)
  robots.txt
  sitemap.xml
  favicon.svg
  manifest.json
```

## Palette

```
#ffffff     fond blanc (hero, sections paires)
#f5f5f5     fond gris clair (sections impaires)
#f5f2ef     warm stone (marquee, surfaces warm)
#0B1829     navy (fond section stats)
#000000     texte principal, footer
#4e4e4e     texte secondaire
#777169     texte muted, icônes
#e5e5e5     bordures
#B8924A     gold — accent (H1 partiel, chiffres stats, bordures cards,
            pill nav active, séparateurs marquee, téléphone, trait footer)
#c9a84c     gold étoiles avis
```

## Typographie

```
Cormorant Garamond 300 — titres (H1 48px, H2 36px, H3 32px)
Inter 400/500           — corps, UI, boutons (15px nav/buttons)
Polices hébergées localement dans public/fonts/
font-display: swap sur les 3 @font-face
```

## Animations (règles absolues)

- GPU-composited uniquement : transform + opacity. JAMAIS width/height/top/left.
- Intersection Observer natif — zéro librairie externe (pas de Framer Motion).
- Tilt 3D et boutons magnétiques désactivés sur (hover: none) / (pointer: coarse).
- useReveal : threshold 0.12, rootMargin "0px 0px -40px 0px", unobserve après trigger.
- Parallax hero : rAF avec cleanup dans useEffect return.
- Marquee : deux spans identiques, paddingRight 3rem, translateX(-50%).

## Composants — règles design

- Cards : radius 20px, shadow inset 0.5px obligatoire, border 1px solid #e5e5e5
- Bouton pill noir : radius 9999px
- Bouton pill warm stone : radius 30px, padding asymétrique 12px 20px 12px 14px
- Label pills sections : bg rgba(184,146,74,0.10), border rgba(184,146,74,0.25)
- Ombres toujours < 0.08 opacité (sauf --shadow-card : 0.4 sur contour net)
- Aucun formulaire — uniquement tel:, mailto:, Google Maps

## SEO

- head() dans src/routes/__root.tsx (PAS dans index.html)
- JSON-LD type LegalService
- lang="fr" sur <html>
- Canonical : https://www.etude-luciani.com (domaine cible final)
- scroll-margin-top: 64px sur toutes les sections ancres

## Déploiement

- Framework : tanstack-start (vercel.json)
- Build command : npm run build
- Output directory : .output/public
- Node.js version : 22.x (.nvmrc présent)
- wrangler.jsonc archivé en .bak (ne pas supprimer)
- Headers sécurité : vercel.json + routeRules dans app.config.ts

## Client

```
Nom          : Étude Luciani
Avocat       : Maître Tom Luciani
Adresse      : 40, rue du Commerce, L-3450 Dudelange, Luxembourg
Téléphone    : +352 20 33 14 56 (permanence 14h-18h)
Fax          : +352 26 52 10 34
Horaires     : Lun-Ven 9h-19h, sur rendez-vous
Langues      : lb, fr, de, en
Domaines     : Droit Civil, Pénal, Commercial, Administratif & Immigration
Barreau      : Luxembourg depuis 24/05/2007
Fondé        : Novembre 2014
Domaine prod : www.etude-luciani.com (à configurer)
```

## Ne jamais faire

- Modifier les composants React sans permission explicite
- Changer les couleurs hors palette définie ci-dessus
- Ajouter des librairies d'animation externes
- Supprimer les polices locales (régresserait le LCP)
- Toucher à Tailwind v4 syntax (pas de tailwind.config.js)
- Supprimer wrangler.jsonc.bak
