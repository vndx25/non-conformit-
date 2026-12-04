# Suivi NC – Ferraillage

Application web d'un seul fichier (`suivi-nc-ferraillage.html`) pour suivre les non-conformités de l'atelier, inspirée du fichier Excel « Ferraillage 2026 ».

## Démarrage

Double-cliquez sur `suivi-nc-ferraillage.html` — il s'ouvre dans n'importe quel navigateur (Chrome, Edge, Firefox), même sans internet. Aucune installation.

Les 640 défauts de 2026 sont déjà chargés.

## Fonctions

| Onglet | Usage |
|---|---|
| **➕ Saisie rapide** | Un formulaire unique. Date / fournisseur / catégorie / état sont mémorisés d'une saisie à l'autre : on ne saisit que la réf., les quantités et le motif, puis **Entrée**. Les listes se complètent automatiquement (réf. produit, fournisseur, motifs déjà utilisés). |
| **📋 Registre** | Tous les défauts, triables par colonne (clic sur l'en-tête), filtrables par recherche, réf. OF, fournisseur, catégorie et période. |
| **📊 Taux de rebut par Réf. OF** | Une ligne par référence produit : nombre de défauts, quantités ferraillée/produite, **taux de rebut = Σ qté ferraillée / Σ qté produite**. Triable par clic d'en-tête (défaut : taux décroissant). Clic sur une ligne → affiche les défauts de cette référence. |
| **💾 Sauvegarde** | Export/import `.json` (sauvegarde complète, transfert vers un autre poste) et export `.csv` ouvrable dans Excel. |

## Important — stockage

Les données sont enregistrées dans le navigateur du poste (localStorage) : elles persistent d'une session à l'autre, mais restent **locales à ce navigateur**. Faites une sauvegarde `.json` régulièrement (onglet 💾) et pour partager entre plusieurs postes, utilisez export/import.
