# Publier une nouvelle version NOVA MDM TOOL

Ce guide décrit la partie manuelle laissée au mainteneur : compiler le Setup et l’ajouter à la release GitHub. Les mises à jour de l’application lisent leur lien depuis Firebase `/app_config/update`.

## État du test de mise à jour — 30/12/2026

- La version **1.0.0** a été compilée et installée localement. Elle n’est pas publiée sur GitHub.
- Les sources sont passées en **1.0.1** : `Program.Version`, les attributs d’assembly, `#define MyAppVersion` et le nom du Setup attendu.
- Le brouillon GitHub **NOVA MDM TOOL v1.0.1** est préparé avec le tag `v1.0.1` et les notes de version.
- Le Setup **1.0.1** reste à compiler puis à joindre au brouillon avant publication.

## 1. Avant de compiler

- `Program.Version` dans `NovaMDM_WPF.cs` vaut **1.0.1**.
- `AssemblyInformationalVersion` vaut **1.0.1** et `AssemblyVersion`/`AssemblyFileVersion` valent **1.0.1.0**.
- `#define MyAppVersion` dans `installer/NovaMDM.iss` vaut **1.0.1**.
- Une annonce de mise à jour n’est proposée que si `ver != Program.Version`. C’est pourquoi la version cible est **1.0.1** face à l’installation **1.0.0**.

## 2. Compiler le Setup

Lancer la compilation de l’installeur avec l’outil habituel. Le fichier attendu à la racine du projet est :

```text
NOVAMDMTOOL_Setup_v1.0.1.exe
```

Ne pas renommer ce fichier avant de l’ajouter à la release.

## 3. Publier la release GitHub

1. Ouvrir **Releases** du dépôt public, puis le brouillon **NOVA MDM TOOL v1.0.1**.
2. Vérifier que le tag **v1.0.1** est sélectionné sur la cible **main**.
3. Dans **Attach binaries by dropping them here or selecting them**, ajouter `NOVAMDMTOOL_Setup_v1.0.1.exe`.
4. Renseigner le SHA-256 du Setup dans les notes, à la ligne prévue.
5. Vérifier que la release n’est pas cochée **Pre-release**.
6. Cliquer sur **Publish release**.

L’URL de téléchargement direct devient :

```text
https://github.com/novamdmtool-hub/novamdmtool-releases/releases/latest/download/NOVAMDMTOOL_Setup_v1.0.1.exe
```

Le nom du fichier dans l’URL doit correspondre **exactement** au nom de l’asset téléversé, majuscules et extension comprises. Après publication, GitHub crée le tag `v1.0.1` et le rend public.

## 4. Activer l’annonce dans l’administration NOVA

L’annonce Firebase doit être publiée après l’upload du Setup :

- **Version cible** : `1.0.1` uniquement, sans préfixe ni espace.
- **Lien de téléchargement** : l’URL directe GitHub ci-dessus.
- **Notes de version** : une nouveauté par ligne.
- **Forcer la mise à jour** : décoché pour un test où le client peut choisir « Plus tard ».
- Cliquer sur **Publier la mise à jour** (ou appeler le même `SetAppUpdate` via l’API admin).

La version d’annonce, le lien, le texte, `active=true` et `forced=false` sont enregistrés dans `/app_config/update`. Le client ne propose la mise à jour qu’à un compte **non administrateur** : le code exempte les administrateurs de la fenêtre de mise à jour.

## 5. Contrôles après publication

- Ouvrir l’URL directe dans un navigateur et vérifier que le téléchargement du Setup 1.0.1 démarre.
- Calculer l’empreinte SHA-256 du Setup :

```powershell
Get-FileHash ".\NOVAMDMTOOL_Setup_v1.0.1.exe" -Algorithm SHA256
```

- Fermer NOVA 1.0.0, le relancer avec un compte client non administrateur et vérifier que la fenêtre propose **Installer la version 1.0.1**.
- Cliquer sur le bouton, attendre le téléchargement et la relance automatique, puis vérifier que l’application affiche **v1.0.1**.

## 6. Version suivante

1. Incrémenter `Program.Version` et les attributs d’assembly dans `NovaMDM_WPF.cs`.
2. Passer `#define MyAppVersion` dans `installer/NovaMDM.iss` à la même version.
3. Compiler un nouveau Setup avec son nouveau nom de fichier.
4. Créer une nouvelle release avec un nouveau tag, par exemple `v1.0.2`, et y joindre le nouveau Setup.
5. Mettre à jour la version cible et l’URL directe contenant le nouveau nom de fichier dans le panneau admin.

Chaque brouillon de release reste invisible du public jusqu’à la publication. Ne pas téléverser les sources, mots de passe, licences ou fichiers de configuration privés dans ce dépôt public.
