# NOVA MDM TOOL — Releases officielles

Bienvenue sur le dépôt officiel des **installateurs Windows et mises à jour de NOVA MDM TOOL**.

Ce dépôt est public et contient uniquement les fichiers distribuables de l’application. Il n’héberge pas le code source.

## Télécharger la dernière version

**[Ouvrir la dernière release](https://github.com/novamdmtool-hub/novamdmtool-releases/releases/latest)** · **[Site officiel NOVA](https://novamdmtool.com)**

1. Dans la dernière release, télécharge le fichier `NOVAMDMTOOL_Setup_vX.Y.Z.exe`.
2. Compare son empreinte SHA-256 avec celle indiquée dans les notes de cette release.
3. Lance le Setup et laisse l’assistant terminer l’installation.

> Ne télécharge pas l’exécutable depuis un autre dépôt ou un miroir non officiel.

## Mises à jour

Quand une nouvelle version est publiée ici, NOVA MDM TOOL peut la proposer automatiquement depuis son interface. La mise à jour télécharge le Setup officiel, l’installe puis redémarre l’application.

| Élément | Convention |
| --- | --- |
| Dépôt | `novamdmtool-hub/novamdmtool-releases` |
| Format du fichier | `NOVAMDMTOOL_Setup_vX.Y.Z.exe` |
| Type de release | Release GitHub publiée, non préliminaire |
| Empreinte | SHA-256 indiquée dans les notes de release |

## Vérifier le téléchargement

Dans PowerShell, depuis le dossier du Setup :

```powershell
Get-FileHash .\NOVAMDMTOOL_Setup_v1.0.1.exe -Algorithm SHA256
```

L’empreinte doit correspondre exactement à celle publiée dans les notes de la release.

## Assistance

- Site officiel : <https://novamdmtool.com>
- Dépôt public : <https://github.com/novamdmtool-hub/novamdmtool-releases>
- Releases : <https://github.com/novamdmtool-hub/novamdmtool-releases/releases>

Les liens de téléchargement directs ne sont valides que si le Setup correspondant est effectivement joint à la release publiée.
