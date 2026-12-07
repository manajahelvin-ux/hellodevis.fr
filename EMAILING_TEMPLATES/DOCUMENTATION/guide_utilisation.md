# Guide d'utilisation — Kit d'4 templates emailing B2B

## 1. Arborescence livrée

```
EMAILING_TEMPLATES/
├── 01_UBEPRO_COMMERCE/
│   ├── index.html              ← Template prêt à envoyer
│   └── assets/                 ← Logo, hero, visuels, icônes
├── 02_UBEPRO_PROFESSIONNEL/
│   ├── index.html
│   └── assets/
├── 03_PARITEL_FIBRE/
│   ├── index.html
│   └── assets/
├── 04_STILL_MANUTENTION/
│   ├── index.html
│   └── assets/
└── DOCUMENTATION/
    ├── contenus_commerciaux.md      ← Textes complets + sources
    ├── objets_et_preheaders.md      ← 3 objets + préheader par template
    └── guide_utilisation.md         ← Ce fichier
```

---

## 2. Prévisualiser un template

1. Ouvrir le `index.html` dans un navigateur (Chrome/Edge) — le rendu est immédiat.
2. Les images sont en **chemins relatifs** (`assets/...`) : ne pas déplacer le fichier seul, garder le dossier complet.
3. Pour un aperçu mobile : mode responsive des DevTools (largeur 375 px).

---

## 3. Modifier les contenus

Chaque balise modifiable est repérée dans le HTML par :

```html
<!-- [MODIFIER] … -->
```

| À changer | Où |
|---|---|
| Objet de l'email | `<title>` + balise `<title>` du head (l'objet réel se règle dans l'outil d'envoi : cf. `objets_et_preheaders.md`) |
| Préheader | `<div class="preheader">` en haut du `<body>` |
| Titre principal | `<h1>` marqué `<!-- [MODIFIER] Titre principal -->` |
| Textes | paragraphes marqués `<!-- [MODIFIER] Texte … -->` |
| Lien du CTA | `<a href="…">` dans le bloc marqué `<!-- [MODIFIER] Lien du CTA -->` |
| Logo | `<img src="assets/logo-….png">` |
| Images | `<img src="assets/…">` — remplacer le fichier en gardant le même nom, ou changer le `src` |
| Mentions légales / désinscription | bloc pied de page marqué `<!-- [MODIFIER] Mentions légales -->` et `<!-- [MODIFIER] Liens de campagne -->` |

### Règles à respecter en modification
- **Ne jamais** transformer un texte HTML en image (délivrabilité + accessibilité).
- Garder `alt` sur chaque `<img>` et le mettre à jour si l'image change.
- Ne pas dépasser 600 px de largeur de conteneur.
- Après modification : rouvrir dans un navigateur et vérifier mobile (375 px).

---

## 4. Envoyer via un outil (Brevo, Mailchimp, Outlook, etc.)

1. **Collecter le code** : ouvrir `index.html` dans un éditeur de texte → tout sélectionner → copier.
2. **Coller en mode « HTML source »** de l'outil d'envoi (jamais en mode riche).
3. **Héberger les images** : importer le dossier `assets/` dans le gestionnaire de médias de l'outil, puis remplacer les `src="assets/…"` par les URL publiques générées. *Astuce : dans Brevo/Mailchimp, l'import du HTML réécrit automatiquement les chemins si les images sont déjà téléversées.*
4. **Configurer** : objet + préheader depuis `objets_et_preheaders.md`, expéditeur à jour, lien de désinscription fourni par l'outil (remplacer les `href="#"`).
5. **Tester** : envoyer un test à soi-même → vérifier (a) images affichées, (b) images bloquées (le texte reste lisible), (c) mobile, (d) Outlook si possible.

---

## 5. Spécifications techniques respectées

| Exigence | Réponse dans les templates |
|---|---|
| Structure tableaux HTML | 100 % `<table role="presentation">` |
| CSS inline | tous les styles essentiels en `style=""` ; `<style>` en tête limité au reset + media queries |
| Largeur 600 px | `width="600" max-width:600px"` + fluidité en mobile |
| Responsive | `@media (max-width:620px)` : empilement des colonnes (`.stack`, `.col-3`, `.col-prod`), boutons pleine largeur |
| Pas de JS / formulaires | aucun `<script>`, aucun `<form>` |
| Alt text | présent sur **toutes** les images (icônes décoratives : `alt=""`) |
| Polices de secours | `Arial, Helvetica, sans-serif` partout ; `Arial Narrow` (Paritel) et `Arial Black` (STILL) avec fallbacks |
| Outlook | conditionnels MSO (`PixelsPerInch`), attributs `cellpadding/cellspacing/border`, pas de CSS moderne non supportée (flex, grid) |
| Gmail / Yahoo / Apple Mail | media queries + styles inline (compatibles) |
| Version sans images | fonds colorés en HTML + texte intégral hors images : le message reste complet |
| Lien désinscription + mentions | pied de page de chaque template |
| Commentaires HTML | en-tête de fichier + repères `[MODIFIER]` |

**Délivrabilité :** poids total maîtrisé (visuels JPEG optimisés ~15–145 ko, icônes PNG < 2 ko). Avant envoi de masse : valider l'authentification domaine (SPF, DKIM, DMARC) et la présence d'une adresse physique dans les mentions.

---

## 6. Direction artistique — pourquoi les 4 se distinguent

| Template | ADN visuel | Code couleur | Structure distinctive |
|---|---|---|---|
| 01 UbePro Commerces | Chaleureux, vitrine allumée, « rassurant retail » | Blanc + corail `#EB5846` + anthracite | Hero sombre haut + stats en bandeau noir |
| 02 UbePro Professionnel | Industriel, « forteresse » | Anthracite `#1f2124` + corail, header sombre, bande claire en milieu de page | Header/footer sombres encadrant le contenu clair, liste bénéfices empilée |
| 03 Paritel Fibre | Corporate tech, frais et fiable | Bleu nuit `#0C2340` + cyan `#00C3E9` | Grille 6 arguments sur fond blanc, bloc offre inversé, témoignage client |
| 04 STILL Manutention | Industrie-bold, « catalogue engins » | Noir `#222222` + orange `#F96915` | Bandeau orange logo, titres capitales lourdes, grille 3 produits, **CTA double achat/location** |

---

## 7. Contrôle qualité (checklist avant envoi)

- [x] Brief respecté pour chaque template (cible, solution, objectif)
- [x] Identité de marque respectée (UbePro corail/anthracite ; Paritel bleu/cyan ; STILL noir/orange)
- [x] Informations commerciales exactes — sources documentées dans `contenus_commerciaux.md`, aucun prix/performance inventé
- [x] Visuels cohérents avec chaque secteur (commerce, entrepôt, open-space, logistique)
- [x] Équilibre texte/image : 55/45, 55/45, 60/40, 50/50
- [x] Texte 100 % HTML (jamais d'image de texte)
- [x] Lisibilité mobile (empilement à 375 px vérifié structurellement)
- [x] Compatibilité email (tables + inline + conditionnels MSO)
- [x] CTA visibles, action claire, uniques (double CTA justifié sur STILL : achat/location)
- [x] **Templates 01 et 02 : aucun nom Verisure ni VEDIS** — marque blanche UbePro uniquement
- [x] Différenciation réelle des 4 designs (cf. tableau §6)
- [x] Objet ×3 + préheader ×1 + titre + texte + CTA documentés
- [ ] Liens de désinscription réels à brancher (voir §8)
- [ ] Landing pages de destination à confirmer par le client

---

## 8. Ressources manquantes / à fournir par le client

Les éléments suivants **n'étaient pas disponibles** dans les ressources du dépôt. Des emplacements clairement identifiés ont été utilisés (aucun contenu inventé à leur place) :

| # | Ressource | État | Où c'est signalé |
|---|---|---|---|
| 1 | **Fichier vectoriel officiel du logo UbePro** (SVG/EPS) | Logo reconstruit à partir de la version publique du site securite.ubepro.fr (PNG) | `assets/logo-ubepro-*.png` — à remplacer si le fichier officiel est fourni |
| 2 | **Landing page de sécurisation fournie (fichier source)** | Non présente dans le dépôt ; identité reconstituée d'après la landing publique securite.ubepro.fr (blanc + corail `#EB5846` + anthracite) | En-tête HTML templates 01/02 ; à revalider si la charte exacte diffère |
| 3 | **Ancien template STILL** | Non présent dans le dépôt — conformément au brief, une **nouvelle** direction artistique a été créée (aucune reproduction) | Template 04 |
| 4 | **Liens de désinscription de campagne** (URLs de votre outil d'envoi) | Placés en `href="#"` (Paritel/STILL) ou vers les pages publiques Hellodevis (UbePro) | Pieds de page, repère `[MODIFIER] Liens de campagne` |
| 5 | **Mentions légales éditeur STILL France** (raison sociale, SIRET, adresse FR) | Emplacement réservé avec note « ÉDITEUR À CONFIRMER » — non inventé | Pied de page template 04 |
| 6 | **Adaptation éventuelle des pages de destination** (URLs finales de campagne) | URLs réelles des sites officiels utilisées (securite.ubepro.fr, offre.paritel.fr, fr.still.shop, still.fr) | Boutons CTA — à remplacer si des URLs de tracking (UTM) sont fournies |
| 7 | **Tarifs à afficher** (le cas échéant) | Volontairement absents — aucun prix inventé | `contenus_commerciaux.md` |

**Sans bloquer la production :** les 4 templates sont exploitables en l'état dès que les points 4 et 6 sont renseignés ; les points 1, 2, 5 et 7 sont des améliorations à intégrer dès réception.

---

## 9. Checklist « une minute » avant chaque envoi

1. Objet + préheader copiés depuis `objets_et_preheaders.md` ?
2. Tous les `href="#"` remplacés par les vraies URLs ?
3. Images téléversées dans l'outil et `src` à jour ?
4. Test d'envoi à soi-même passé (desktop + mobile + images bloquées) ?
5. Mentions légales à jour (expéditeur, adresse, droits CNIL/RGPD) ?
6. UbePro uniquement, zéro nom de tiers sur les templates 01/02 ?
