# BLOCBOOK · versions

Les versions publiées de l'application Windows BLOCBOOK, dans [Releases](../../releases).

L'application regarde la dernière Release au démarrage, puis toutes les 6 heures : quand elle est plus récente,
une bannière l'annonce en haut de l'app, et « Mettre à jour » l'installe.

Le code de BLOCBOOK n'est pas ici : seuls les `.exe` publiés le sont.

## Publier une version

Pousser une branche `publier/x.y.z` contenant :

- `parties/` : le `.exe` découpé en morceaux de moins de 50 Mo (`split -b 45M`) ;
- `nom.txt` : le nom du `.exe` (`BLOCBOOK-x.y.z-portable.exe`) ;
- `version.txt` : `x.y.z` ;
- `sha256.txt` : l'empreinte SHA-256 du `.exe` ;
- `notes.md` : les nouveautés, une par ligne avec un tiret (la bannière affiche les premières).

L'action « Publier une version » recolle le `.exe`, vérifie l'empreinte, crée la Release `vx.y.z`, puis efface la branche.
