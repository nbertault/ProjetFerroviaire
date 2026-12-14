# ProjetFerroviaire

Point d'entrée du projet **API et outillage** (ENSIM 3A — S7, informatique) :
une application de gestion d'un réseau ferroviaire, découpée en trois dépôts
réunis ici par des **sous-modules git**.

## Les trois dépôts

| Dépôt | Rôle | Branche suivie | Lien |
|---|---|---|---|
| `cartographie-lib` | Bibliothèque du domaine : gares, quais, chemins de fer, voies. API Java pure, sans Spring ni persistance. | `master` | <https://github.com/nbertault/cartographie-lib> |
| `gestion-app` | Application Gestionnaire : API REST générée depuis une spécification OpenAPI, services métier, persistance H2. | `master` | <https://github.com/nbertault/gestion-app> |
| `usager-app` | Application Usager : IHM et consommation de l'API REST du Gestionnaire. Aucune donnée métier propre. | `master` | <https://github.com/nbertault/usager-app> |

Chaque dépôt possède deux branches : `master` (état stable) et `nbertault`
(branche de travail personnelle, fusionnée en fast-forward dans `master`).

## Structure

```
ProjetFerroviaire/
├── .gitmodules            déclaration des trois sous-modules
├── README.md              ce fichier
├── doc/
│   └── conception/        livrables des travaux 1 et 2 (diagrammes + OpenAPI)
├── cartographie-lib/      sous-module -> nbertault/cartographie-lib
├── gestion-app/           sous-module -> nbertault/gestion-app
└── usager-app/            sous-module -> nbertault/usager-app
```

## Récupérer le projet

Clonage complet, sous-modules compris :

```bash
git clone --recurse-submodules https://github.com/nbertault/ProjetFerroviaire.git
```

Si le dépôt a déjà été cloné sans les sous-modules :

```bash
git submodule update --init --recursive
```

## Mettre à jour les sous-modules

Un sous-module épingle un **commit précis**, pas une branche : après de nouveaux
commits dans l'un des trois dépôts, l'umbrella affiche `modified: <dépôt> (new commits)`
et doit être re-committé pour rester à jour.

```bash
git submodule update --remote --merge
git add cartographie-lib gestion-app usager-app
git commit -m "mise a jour des pointeurs des sous-modules"
git push
```

Pour travailler dans un sous-module, il suffit d'y faire un `git checkout master`
puis `git pull` : ce sont de véritables dépôts, avec leur propre historique.

## Documentation de conception

Le dossier [`doc/conception/`](doc/conception/README.md) contient les livrables
des travaux 1 et 2 du sujet :

- six diagrammes PlantUML (sources `.puml` et rendus PNG) : modèle de la
  cartographie, API de la bibliothèque, MVC du Gestionnaire, MVC de l'Usager,
  modèle des trains et des réservations, architecture applicative ;
- `openapi-spec-ferroviaire.json`, la spécification OpenAPI 3.0.3 de l'API REST
  (35 opérations, 22 chemins, 23 schémas), à l'origine du code généré dans
  `gestion-app`.

## Environnement

Java 21, Maven 3.9, Spring Boot 4.0, `openapi-generator-maven-plugin` 7.15.0,
PlantUML 1.2026.10.
