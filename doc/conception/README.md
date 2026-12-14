# Conception - TP API et outillage

Livrables des **travaux 1 et 2** du sujet : diagrammes de classes et définition des API.

## Contenu

| Fichier | Rôle |
|---|---|
| `01-modele-cartographie.puml` | Modèle du domaine de la bibliothèque (gares, quais, chemins de fer, voies, aiguillages) |
| `02-api-cartographie.puml` | API Java de `cartographie-lib` (travail 2, première partie) |
| `03-mvc-gestionnaire.puml` | Composants MVC de l'application Gestionnaire |
| `04-mvc-usager.puml` | Composants MVC de l'application Usager et appel REST |
| `05-modele-trains-trajets.puml` | Modèle du domaine : trains, wagons, places, trajets, réservations |
| `06-architecture-applicative.puml` | Synthèse : interactions entre les composants de l'architecture applicative |
| `openapi-spec-ferroviaire.json` | Spécification OpenAPI 3.0.3 de l'API REST (travail 2, seconde partie) |
| `png/*.png` | Rendu des six diagrammes |

Les fichiers `.puml` sont les sources ; les PNG sont générés à partir d'eux.

## Travail 1 - diagrammes de classes

Le sujet demande « un ou plusieurs diagrammes de classe en s'appuyant sur le modèle MVC et
mettant en avant les interactions entre les composants de l'architecture applicative ».
D'où le découpage :

1. **Modèle** (`01`) : le domaine métier de la bibliothèque. Pas de Spring, pas de JPA.
2. **API de la bibliothèque** (`02`) : le contrat `CartographieService`, son implémentation,
   les exceptions et le graphe `Reseau` utilisé pour le calcul de distance.
3. **Vue / Contrôleur / Service / Repository** de l'application Gestionnaire (`03`),
   avec les interfaces générées par OpenAPI (`TrainApi`…).
4. **Idem pour l'application Usager** (`04`), qui ne possède aucune donnée métier et
   consomme l'API REST du Gestionnaire.
5. **Modèle du parc, des trajets et des réservations** (`05`) : `Train`, `Wagon`, `Place`,
   `Trajet`, `Arret`, `Reservation`, `Usager`.
6. **Synthèse** (`06`) : reproduction de la figure « Architecture applicative » du sujet,
   avec les mêmes composants mais explicités par des classes.

### Choix de modélisation

- `Gare` porte `nom` et `nombreQuais` (conforme au code déjà écrit dans `cartographie-lib`
  et à l'entité `GareDAO` du sujet). Le **détail** d'un quai est porté par l'entité `Quai`
  (`numero`), nécessaire aux usagers qui doivent connaître leur quai de départ.
- `CheminDeFer` contient `distance` et **compose** `1..*` `Voie` ; une `Voie` a un sens unique
  (`Sens.ALLER` / `Sens.RETOUR`) et une vitesse maximale, ce qui correspond au texte du sujet.
- `Aiguillage` relie deux `Voie` : c'est le point de changement de voie.
- `calculerDistance` / `cheminLePlusCourt` traitent le réseau comme un graphe pondéré
  (gares = sommets, chemins de fer = arêtes) et s'appuient sur Dijkstra : c'est la réponse à
  « deux gares peuvent être reliées par une succession de chemins de fer ».

### Régénérer les images

```bash
java -jar plantuml.jar -charset UTF-8 -tpng -o png conception/*.puml
```

Les fichiers contiennent `!pragma layout smetana`, ce qui évite d'installer GraphViz.

## Travail 2 - définition des API

### API de la bibliothèque (`02-api-cartographie.puml`)

Le contrat `CartographieService` couvre les cas d'utilisation du gestionnaire de cartographie :

| Cas d'utilisation | Méthodes |
|---|---|
| gérer gare | `listerGares`, `consulterGare`, `ajouterGare`, `modifierGare`, `supprimerGare` |
| gérer les quais | `ajouterQuai`, `supprimerQuai` |
| gérer un chemin de fer | `listerCheminsDeFer`, `creerCheminDeFer`, `supprimerCheminDeFer` |
| gérer voie / associer | `ajouterVoie`, `associerCheminDeFerGare` |
| calculer distance | `calculerDistance` |

La bibliothèque n'expose **aucun** type de persistance : elle reste utilisable hors Spring.

### API REST (`openapi-spec-ferroviaire.json`)

35 opérations réparties en 22 chemins, groupées par tags :

| Tag | Opérations principales |
|---|---|
| `cartographie` | `/gares`, `/gares/{id}`, `/gares/{id}/quais`, `/chemins-de-fer`, `/chemins-de-fer/{id}/voies`, `/distance` |
| `train` | `/train/consulter`, `/trains`, `/trains/{matricule}`, `/trains/{matricule}/wagons` |
| `trajet` | `/trajets`, `/trajets/{id}`, `/trajets/{id}/train`, `/trajets/{id}/arrets` |
| `reservation` | `/reservations`, `/reservations/{id}` |
| `usager` | `/usagers`, `/usagers/{id}` |

Le scénario d'utilisation n°4 du sujet (deux usagers dans le même train sur la section C-B)
est couvert par `POST /reservations` avec une gare de départ et une gare d'arrivée distinctes
du trajet complet, plus `GET /trajets` pour la recherche.

### Choix techniques

- **OpenAPI 3.0.3** plutôt que 3.1 : support complet et sans surprise par
  `openapi-generator-maven-plugin` 7.15.0 avec le générateur `spring`.
- Les schémas `XxxCreation` séparent les données d'entrée des représentations renvoyées
  (pas d'`id` en entrée, pas de `readOnly` à gérer côté client).
- L'`operationId` `consulterTrain` sur `/train/consulter` est **imposé par le sujet** :
  `TrainController` utilise `TrainApi.PATH_CONSULTER_TRAIN`. La génération a été vérifiée,
  elle produit bien :

  ```java
  public interface TrainApi {
      public static final String PATH_CONSULTER_TRAIN = "/train/consulter";
  ```

- Le schéma `Train` expose `matricule` et `wagons`, ce qui correspond au test
  `TrainServiceTest.creer_matricule_ok()` du sujet.
- Les tags servent à documenter ; le nom des interfaces générées vient du premier segment
  d'URL (`/train/...` → `TrainApi`, `/trajets` → `TrajetsApi`). C'est le comportement par
  défaut du générateur (`useTags=false`), et c'est ce que le sujet attend.

### Vérification effectuée

La spécification a été passée au plugin `openapi-generator-maven-plugin` 7.15.0 avec la
configuration exacte du sujet (`spring`, `spring-boot`, `interfaceOnly`, `useSpringController`,
`useJakartaEe`, `openApiNullable=false`). Génération réussie, 23 modèles et 8 interfaces
produits, dont `Train`, `Trajet`, `Gare`, `TrainApi` et `TrajetsApi`.

## Suite

Le fichier `openapi-spec-ferroviaire.json` sera copié dans
`gestion-app/src/main/resources/openapi/` au travail 20.
