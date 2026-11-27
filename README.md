# Fun Fitness Wellness Center — Site Web

Site vitrine **one-page** (SPA) premium pour le **Fun Fitness Wellness Center**, salle de sport & wellness à **Sidi Abbad, Marrakech**.

- **Fichier unique** : `index.html` (HTML + CSS + JavaScript inline, aucune étape de build).
- **Design mobile-first** 360–430 px, sans débordement horizontal, 60 fps.
- **Traduction FR / EN** complète (persistée dans `localStorage`).
- **SEO** : métadonnées, Open Graph, Twitter Card, JSON-LD `HealthClub`, favicon SVG inline.

---

## 🚀 Aperçu rapide

Ouvrir `index.html` dans un navigateur suffit. Pour un environnement propre avec un serveur local :

```bash
cd fun-fitness-wellness-center
python -m http.server 8080
# puis ouvrir http://localhost:8080/
```

*(ou `npx serve`, `php -S localhost:8080`, l’extension VSCode « Live Server », etc.)*

---

## ✨ Fonctionnalités

| Domaine | Détail |
| --- | --- |
| **Pages (SPA)** | `#accueil` · `#espaces` · `#planning` · `#abonnements` · `#contact` — routage par hash, titre & meta description dédiés à chaque route |
| **Planning** | 25 cours sur Lun–Dim, filtres par jour et par discipline (aqua / Les Mills / cardio / renforcement) |
| **Réservation** | Modale 3 étapes, code de session `#FF-XXXX`, validation, écran de succès |
| **WhatsApp** | Lien profond `https://wa.me/212663388388` avec message pré-rempli |
| **Calendrier** | Export `.ics` (invitation iCalendar) de la séance réservée |
| **Espaces** | Grille bento : musculation, cardio, studio, Miha Bodytec EMS, piscine chauffée |
| **Design** | Hero, stats animées, marquee, carrousel de cartes (deck), avis Google, carte OpenStreetMap |
| **Accessibilité** | Skip-link, focus-visible, piège de focus dans la modale, contraste AA+, `aria-*` sur les contrôles |
| **Perf** | Images Unsplash `auto=format&fit=crop&q=85`, lazy loading sous la ligne de flottaison, fallback `onerror` |

---

## 🎨 Design system

| Rôle | Couleur | Hex |
| --- | --- | --- |
| Obsidienne (fond) | `--obsidian` | `#0B0C0E` |
| Charbon | `--charcoal` | `#121316` |
| Carte ardoise | `--slatecard` | `#181A1F` |
| Cramoisi (CTA / accents) | `--crimson` | `#C81018` |
| Cramoisi clair (texte sur fond sombre, AA) | `--crimsonlight` | `#FF5A61` |
| Argent clair (texte secondaire) | `--silverlight` | `#AEB2B8` |

Polices : **Barlow Condensed** (titres, display) + **Plus Jakarta Sans** (corps).

---

## 📝 Personnalisation

- **Coordonnées** : téléphone `06 63 38 83 88`, WhatsApp `212663388388`, Instagram `@funfitnessmarrakech` — à mettre à jour dans le `<head>`, le pied de page, la modale de réservation et le JSON-LD.
- **Planning** : l’objet `SCHEDULE` (JS inline) contient les 25 cours ; chaque entrée possède `title` / `desc` FR+EN, `room`, `coach`, `duration`, `category` et `days`.
- **Tarifs** : trois offres (`student`, `flex`, `annual`) dans la section abonnements.
- **Textes** : le dictionnaire `I18N` centralise toutes les chaînes FR/EN ; chercher `const I18N` dans le JS inline.
- **Images** : remplacez les URLs Unsplash par vos propres photos (idéalement en 1600 px de large).

---

## ⚠️ Note CDN Tailwind

Le site utilise le **CDN Play de Tailwind** (`cdn.tailwindcss.com`) pour un démarrage sans build — pratique pour ce site vitrine, mais **non recommandé en production** (bande passante, temps de compilation côté client). Pour un déploiement à fort trafic, compilez Tailwind en CSS statique (CLI Tailwind ou PostCSS) et remplacez le `<script>` par la feuille de style générée.

---

## 🖼️ Crédits photos

Photographies fournies par [Unsplash](https://unsplash.com) (licence Unsplash). Identifiants intégrés avec les paramètres `auto=format&fit=crop&q=85`.

---

## 🌐 Déploiement

Le site est statique : déployable partout.

### GitHub Pages

1. Créez un dépôt et poussez ce dossier.
2. *Settings → Pages → Source :* `main` / `root`.
3. Renseignez l’URL finale dans la balise `canonical` et les balises `og:url` / `twitter:url`.

### Vercel / Netlify

- **Vercel** : importez le dossier ; framework « Other », build/`output` vides.
- **Netlify** : glissez-déposez le dossier, ou connectez le dépôt ; répertoire de publication : racine.

---

## 🗂️ Commandes Git

```bash
cd fun-fitness-wellness-center
git init
git add .
git commit -m "feat: Fun Fitness Wellness Center — site one-page FR/EN"
git branch -M main
git remote add origin https://github.com/<utilisateur>/<depot>.git
git push -u origin main
```

---

## 🧭 Améliorations récentes

- Réinitialisation instantanée du scroll lors des changements de route (compatible `scroll-behavior: smooth`).
- Identifiants de sections renommés (`section-*`) pour éviter tout conflit avec les ancres de routage `#planning`, etc.
- Filtres du planning en **retour à la ligne** sur mobile (plus de chips coupés).
- Cartes du carrousel (deck) : cartes inactives estompées pour un focus clair sur la carte active.
- Carte contact : panneau opaque (contraste AA), pin repositionnée au-dessus du bandeau d’adresse.
