# GARÉo — outils de relevé de terrain en gare

Page d'accueil : `index.html`, avec deux modules :
- `serm-hdf/` : GARÉo SERM HDF (copie du dépôt SERM-HDF du 11/06/2026, inchangée) ;
- `releve-acc/` : GARÉo Relevé ACC (ex-GARÉo Photo), relevé photo des visites ACC.

## GARÉo Relevé ACC

Appli photo hors-ligne : on prend la photo, on la pointe sur le plan (position + direction), on la range (zone libre, un ou plusieurs équipements, aléas, note). Chaque photo est gardée dans l'appli et copiée, déjà nommée, dans Téléchargements.

## Gares intégrées
- **Toulon (TLN)** : plans `releve-acc/plans/TLN/` (RDC · quais, sous-sols, R+1, R+2), tirés directement des DWG des bâtiments 014, 015, 020, 035 et 037 avec `outils/dwg/`. Les sous-sols sont recalés sous le RDC. Zones par niveau d'après l'extraction A7M (bâtiments, locaux, quais).
- **Paris-Austerlitz (PAZ)** : plans `releve-acc/plans/N00…N03.jpg`.

## Entretien ACC (`entretien/`)
Mémo d'entretien de visite, séparé du relevé photo (page et données à part, mêmes mots de passe). Les 155 questions de `Questions_visite_gares.xlsx`, sur téléphone :
- recherche par mot-clé (accents, pluriels et quelques synonymes : clim, pluie, toit…) ;
- filtres par aléa, par moment (« En salle » : historique et gestion ; « En visite » : par espace) et « À répondre » / « À approfondir » ;
- réponse en un appui (Oui / Non / Ne sait pas, choix), précision libre, étoile ;
- exports : synthèse HTML par aléa, tableau CSV, fichier de fusion pour rassembler les réponses de plusieurs téléphones.

## Accès
Prénom + mot de passe. Un mot de passe ouvre toutes les gares, un autre ouvre Toulon seulement (Austerlitz reste grisée, un appui redemande son mot de passe). Seules les empreintes SHA-256 sont dans le code : barrière légère, pas une vraie sécurité. Les mots de passe se transmettent hors dépôt.

## Mise en ligne (GitHub Pages)
1. github.com → New repository → `gareo-photo` (public) → Create.
2. « uploading an existing file » → glisser **tout le contenu** de ce dossier (index.html, sw.js, manifest.webmanifest, icônes, dossier `plans/`) → Commit.
3. Settings → Pages → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)` → Save.
4. Après 1 à 2 min : `https://tonybego33.github.io/gareo-photo/releve-acc/`

## Sur le téléphone
- Ouvrir l'adresse dans Chrome, menu ⋮ → **Ajouter à l'écran d'accueil**.
- Vérifier le badge de version en bas à droite.
- Après une mise à jour : ouvrir avec `?v=2` (incrémenter) pour forcer la nouvelle version.

## ZIP classé
Onglet **Export → 📦 Télécharger le ZIP classé** : toutes les photos/vidéos rangées par zone puis par équipement, noms explicites, inventaire Excel, relevé, synthèse. Fonctionne directement sur le téléphone.

## Synthèse
Onglet **Export** → **✨ Générer la synthèse** : un fichier HTML autonome (couverture, aléas surlignés, tableau zones × aléas, points d'attention, plans avec photos numérotées et flèches de direction, une fiche par zone). Imprimer en PDF depuis le navigateur.

## Au bureau
Chrome ou Edge sur PC → onglet **Bureau** → charger le relevé `PAZ_releve_….json` → choisir les fichiers `PAZ_0001_…` du dossier `Download` du téléphone (copié par câble USB) → **Exporter le dossier trié**.

Résultat : `PAZ_AAAA-MM-JJ_releve-photo/` avec des dossiers par zone (ordre de prise) puis par équipement, `PAZ_inventaire_photos.csv` (Excel), `_planche/planche.html` (photos numérotées sur le plan), GeoJSON. Les originaux ne sont jamais modifiés.

## Compte rendu Word
Onglet **Export → 📄 Générer le CR Word** : un .docx au format du modèle CR ACC AREP. Une fiche par photo renseignée (couleur = effet, pictos d'aléa, note, photo intégrée), rangée par zone ; points clés et éléments à clarifier pré-remplis depuis les notes ; synthèse par aléa avec les plans annotés ; index des photos. Les styles AREP et les pictos sont dans `cr/base.json` (à mettre en ligne avec le reste). Fonctionne sur téléphone et sur PC (onglet Bureau).
