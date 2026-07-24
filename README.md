# Maison Boyé — Site internet

Site vitrine « demande de création » pour Maison Boyé, atelier français de
jeans façonnés à la main, à l'unité, sur mesure.

## Stack technique

- **Next.js 14** (App Router) + **React 18** + **TypeScript**
- **Tailwind CSS** pour le système de design
- **Framer Motion** pour les animations (révélations au défilement,
  transitions de page, ouverture cinématographique)
- Prêt pour un déploiement sur **Vercel**

## Démarrage en local

```bash
npm install
npm run dev
```

Le site est alors disponible sur `http://localhost:3000`.

```bash
npm run build   # build de production
npm run start   # servir le build de production en local
```

## Structure du projet

```
app/
  layout.tsx              → structure globale (polices, nav, footer, loader)
  page.tsx                → page d'accueil
  maison/                 → présentation de la Maison
  philosophie/            → les quatre principes de la Maison
  savoir-faire/           → le processus de fabrication (8 étapes)
  galerie/                → galerie de détails et de matières
  piece-embleme/          → la pièce emblématique « L'Originelle »
  sur-mesure/             → formulaire de demande de création
  contact/                → coordonnées de l'atelier
  mentions-legales/       → mentions légales (gabarit à compléter)
  confidentialite/        → politique de confidentialité (gabarit à compléter)
  api/demande/route.ts    → réception du formulaire (à connecter à un service d'e-mail)
  sitemap.ts, robots.ts   → SEO technique
  icon.tsx, opengraph-image.tsx → visuels générés dynamiquement (favicon, partage social)

components/
  Nav.tsx                 → navigation fixe, menu mobile plein écran
  Footer.tsx
  Reveal.tsx              → animation de révélation au défilement (signature du site)
  Matricule.tsx           → composant « matricule de pièce », motif visuel récurrent
  PageTransition.tsx       → fondu entre les pages
  Loader.tsx              → rideau d'ouverture (une fois par session)
  DemandeForm.tsx          → formulaire de demande de création

lib/
  fonts.ts                → Fraunces (display), Manrope (texte courant), IBM Plex Mono (matricules)
  images.ts               → registre centralisé des visuels (voir ci-dessous)
```

## Direction artistique

- **Couleurs** : noir chaud (`#0B0B0A`), blanc cassé (`#FAF8F4`), pierre,
  ligne et ombre — une palette volontairement restreinte, sans couleur
  d'accent criarde.
- **Typographies** : Fraunces en italique pour les titres (chaleur et
  caractère), Manrope pour le texte courant (neutralité, lisibilité),
  IBM Plex Mono pour les matricules et données techniques (clin d'œil à
  la précision de l'atelier).
- **Signature visuelle** : le **matricule** (`MB — N°014`) qui accompagne
  chaque pièce est le fil rouge du site. Il rappelle, à chaque page,
  qu'aucune pièce n'est produite en série.
- **Mouvement** : animations lentes (0.8 à 1.4s), easing `cubic-bezier(0.16,
  1, 0.3, 1)` partout, révélations discrètes au scroll, aucune animation
  gratuite. `prefers-reduced-motion` est respecté.

## À compléter avant mise en ligne

1. **Photographies** — `lib/images.ts` référence actuellement des images
   Unsplash utilisées comme gabarit de mise en page. Remplacez-les par la
   photographie réelle de la Maison (atelier, mains de l'artisan, détails
   des pièces, portraits). C'est l'élément le plus important pour la
   crédibilité du site.
2. **Formulaire de demande** — `app/api/demande/route.ts` journalise
   actuellement les demandes sans envoyer d'e-mail. Connectez un service
   transactionnel (Resend, Postmark, SendGrid…) — le fichier contient un
   exemple d'intégration avec Resend.
3. **Mentions légales et confidentialité** — les pages `/mentions-legales`
   et `/confidentialite` contiennent des gabarits avec des champs entre
   crochets `[...]` à compléter (raison sociale, SIRET, adresse) et à
   faire relire par un professionnel du droit.
4. **Domaine et métadonnées** — remplacez `https://maison-boye.fr` dans
   `app/layout.tsx`, `app/sitemap.ts` et `app/robots.ts` par le nom de
   domaine définitif.
5. **Vidéo d'ouverture (optionnel)** — le cahier des charges mentionne une
   éventuelle vidéo d'ouverture en hero. La structure actuelle utilise une
   image pleine largeur (`app/page.tsx`) ; elle peut être remplacée par une
   balise `<video>` en autoplay/muted/loop dès qu'un fichier vidéo de
   qualité sera disponible.

## Déploiement sur Vercel

1. Poussez ce projet sur un dépôt Git (GitHub, GitLab…).
2. Sur [vercel.com](https://vercel.com), importez le dépôt : Vercel
   détecte automatiquement Next.js, aucune configuration n'est requise.
3. Ajoutez les variables d'environnement nécessaires (par exemple
   `RESEND_API_KEY` si vous connectez l'envoi d'e-mail).
4. Déployez.

## Performance & SEO

- Images optimisées via `next/image` (formats modernes, chargement
  différé automatique).
- Polices auto-hébergées via `next/font` (aucune requête bloquante vers
  Google Fonts au chargement).
- Métadonnées, `sitemap.xml`, `robots.txt`, image Open Graph et favicon
  générés automatiquement.
- Structure statique (SSG) pour l'ensemble des pages de contenu : Core
  Web Vitals optimaux dès le déploiement.
