# Super Barre

Site web statique des recettes de barres et boissons énergétiques **Super Barre**.

## Aperçu local

Ouvrir `index.html` dans un navigateur. Aucun serveur ni outil de compilation nécessaire.

## Publier sur GitHub + Vercel

1. Créer un nouveau dépôt GitHub (par exemple `super-barre`).
2. Ajouter **le contenu** de ce dossier à la racine du dépôt : `index.html`, `assets/` et `README.md`.
3. Dans Vercel, choisir **Add New → Project**, importer le dépôt GitHub et autoriser l'accès si demandé.
4. Dans les paramètres du projet, choisir **Framework Preset : Other**. Laisser **Build Command** vide et **Output Directory** vide (ou `.` si l'interface le demande), puis cliquer sur **Deploy**.
5. Vercel fournit une adresse `*.vercel.app`. Les prochains commits GitHub déclencheront automatiquement un nouveau déploiement.

Important : il faut placer `index.html` directement à la racine du dépôt, **pas** dans un sous-dossier supplémentaire. Ne pas déplacer ou renommer les fichiers dans `assets/` sans mettre à jour les chemins du HTML.

## Contenu

- `index.html` : page d’accueil, 5 fiches recettes, calculateurs de quantités et valeurs nutritionnelles.
- `assets/` : logo et photos du site.

Les valeurs nutritionnelles présentées sur le site sont des estimations issues du rapport de projet. Le site n'a pas de backend, de base de données ou de suivi analytique. Les polices Google peuvent nécessiter une connexion réseau ; des polices de secours sont prévues.
