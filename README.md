# BLOCBOOK · versions

Les versions publiées de l'application Windows BLOCBOOK. Le code de BLOCBOOK n'est pas ici : seuls les `.exe` le sont.

- `derniere.json` (sur `main`) annonce la dernière version : numéro, nouveautés, empreinte SHA-256 et adresses du `.exe`.
- Chaque version a sa branche `versions/x.y.z`, avec le `.exe` découpé en morceaux de moins de 50 Mo
  (la limite de GitHub par fichier).

L'application lit `derniere.json` au démarrage, puis toutes les 6 heures. Quand la version est plus récente,
une bannière l'annonce en haut de l'app ; « Mettre à jour » télécharge les morceaux, vérifie l'empreinte et installe.

Pour publier : `scripts/publier-version.sh notes.md` dans le dépôt de BLOCBOOK.
