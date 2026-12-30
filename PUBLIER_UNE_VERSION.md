# Publier une nouvelle version NOVA MDM TOOL

Ce guide décrit la partie manuelle laissée au mainteneur : compiler le Setup et l’ajouter à la release GitHub. Les mises à jour de l’application lisent leur lien depuis Firebase `/app_config/update`.

## 1. Avant de compiler

- Vérifier que `Program.Version` dans `NovaMDM_WPF.cs` et `#define MyAppVersion` dans `installer/NovaMDM.iss` portent la même version.
- Pour la première version publique, garder **1.0.0**.
- Pour annoncer une mise à jour automatique, la version cible doit être strictement différente de `Program.Version` déjà installée. Le client compare `ver != Program.Version`.
- Ne jamais publier `1.0.0` comme annonce de mise à jour à des clients déjà en `1.0.0` : ils ne verraient pas la proposition. Pour une première mise à jour, compiler et publier une version plus récente (par exemple `1.0.1`).

## 2. Compiler le Setup

Lancer la compilation de l’installeur avec ton outil habituel. Le fichier attendu à la racine du projet est :

```text
NOVAMDMTOOL_Setup_v<version>.exe
```

Ne pas renommer ce fichier avant de l’ajouter à la release.

## 3. Créer et publier la release GitHub

1. Ouvrir **Releases** du dépôt public, puis **Draft a new release**. Un brouillon `v1.0.0` est préparé : vérifier son contenu et le compléter.
2. Dans **Choose a tag**, choisir le tag existant, ou saisir `v<version>` puis cliquer sur **Create new tag**.
3. Vérifier le titre et coller les notes de version.
4. Dans **Attach binaries by dropping them here or selecting them**, ajouter le Setup compilé.
5. Vérifier que la release n’est pas cochée **Set as a pre-release**.
6. Cliquer sur **Publish release** si le brouillon n’est pas déjà publié sous ce nom.

L’URL stable de téléchargement direct devient alors :

```text
https://github.com/novamdmtool-hub/novamdmtool-releases/releases/latest/download/NOVAMDMTOOL_Setup_v<version>.exe
```

Le nom du fichier dans l’URL doit correspondre **exactement** au nom de l’asset téléversé, majuscules et extension comprises.

## 4. Activer l’annonce dans l’administration NOVA

Ouvrir l’administration de l’application, section **Publication de la mise à jour** :

- **Version cible** : `v<version>` uniquement, sans préfixe ni espace (par exemple `1.0.1`).
- **Lien de téléchargement** : recopier l’URL directe ci-dessus pour la version publiée. Le lien ne doit pas pointer vers une page HTML.
- **Notes de version** : une nouveauté par ligne.
- Laisser **Forcer la mise à jour** décoché pour une mise à jour optionnelle.
- Cliquer sur **Publier la mise à jour**.

Cela active `/app_config/update`. Pour la version 1.0.0 actuelle, l’annonce doit rester désactivée : le message est vide et `active=false`.

## 5. Contrôles après publication

- Ouvrir l’URL directe dans un navigateur et vérifier que le téléchargement du Setup démarre.
- Calculer l’empreinte SHA-256 du Setup et l’ajouter aux notes de la release :

```powershell
Get-FileHash ".\NOVAMDMTOOL_Setup_v<version>.exe" -Algorithm SHA256
```

- Depuis un compte client ayant une version installée antérieure, vérifier que la fenêtre de mise à jour propose la nouvelle version et que le téléchargement aboutit.

## 6. Version suivante

1. Incrémenter `Program.Version` et `#define MyAppVersion`.
2. Compiler un nouveau Setup avec son nouveau nom de fichier.
3. Créer une nouvelle release avec un nouveau tag, par exemple `v1.0.1`, et y joindre le nouveau Setup.
4. Mettre à jour la version cible et l’URL directe contenant le nouveau nom de fichier dans le panneau admin.

Chaque brouillon de release peut rester invisible du public jusqu’à la publication. Ne pas téléverser les sources, mots de passe, licences ou fichiers de configuration privés dans ce dépôt public.
