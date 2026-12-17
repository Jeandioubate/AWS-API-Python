# AWS API REST
# AWS API Python – API REST avec API Gateway et Lambda

## 1. Présentation du projet

Ce projet consiste à créer une API REST avec Amazon API Gateway et AWS Lambda en Python.

L'objectif est de mettre en place une API permettant de consulter, ajouter, modifier et supprimer des éléments à travers différentes méthodes HTTP.

Le projet a été réalisé dans le cadre d'un exercice pratique de découverte des services AWS.

## 2. Technologies utilisées

- **Python 3.12** : langage de programmation de la fonction Lambda.
- **AWS Lambda** : exécution du code Python sans gérer de serveur.
- **Amazon API Gateway** : exposition de la fonction Lambda sous forme d'API REST.
- **OpenAPI 3.0** : description de la définition de l'API.
- **Postman** : tests des différentes méthodes HTTP.
- **PyCharm** : environnement de développement.
- **Git et GitHub** : gestion de versions et hébergement du code source.

## 3. Architecture du projet

L'architecture repose sur deux services AWS principaux :

- API Gateway reçoit les requêtes HTTP.
- AWS Lambda exécute le code Python et renvoie une réponse.

API Gateway utilise une intégration Lambda Proxy pour transmettre les requêtes à la fonction Lambda.

**Configuration AWS :**

| Élément | Valeur |
|---|---|
| API REST | API - Python |
| Fonction Lambda | HelloWorldPython |
| Région AWS | eu-west-3 (Paris) |
| Stage | test |
| Ressource | /users |
| Format de définition | OpenAPI 3.0 YAML |

## 4. Méthodes HTTP disponibles

L'API expose quatre méthodes sur la ressource `/users`.

| Méthode | Fonctionnalité |
|---|---|
| GET | Récupérer la liste des éléments |
| POST | Ajouter un nouvel élément |
| PUT | Modifier un élément existant |
| DELETE | Supprimer un élément |

### Exemple de données

```json
{
  "id": 1,
  "name": "Item 1",
  "price": 10.99
}
```

### Exemples de requêtes

**GET – Consulter les éléments**

```http
GET /users
```

**POST – Ajouter un élément**

```json
{
  "id": 4,
  "name": "Item 4",
  "price": 25.99
}
```

**PUT – Modifier un élément**

```json
{
  "id": 4,
  "name": "Item 4 modifié",
  "price": 29.99
}
```

**DELETE – Supprimer un élément**

```json
{
  "id": 4
}
```

## 5. URL de l'API

L'API est déployée sur le stage `test`.

URL de base :

```text
https://olzo3x5wu4.execute-api.eu-west-3.amazonaws.com/test
```

Point d'accès :

```text
https://olzo3x5wu4.execute-api.eu-west-3.amazonaws.com/test/users
```

## 6. Tests avec Postman

Les quatre méthodes HTTP ont été testées avec Postman :

- GET : récupération des trois éléments initiaux.
- POST : ajout d'un nouvel élément.
- PUT : modification de l'élément ajouté.
- DELETE : suppression de cet élément.

Les tests ont permis de vérifier le fonctionnement de l'intégration entre API Gateway et Lambda.

## 7. Structure du projet

```text
aws-api-python/
│
├── lambda_function.py
├── api-template.yaml
├── README.md
└── .gitignore
```

- `lambda_function.py` : code source de la fonction Lambda.
- `api-template.yaml` : définition OpenAPI de l'API Gateway.
- `README.md` : documentation du projet.
- `.gitignore` : fichiers et dossiers exclus du suivi Git.

## 8. Installation et utilisation

### Prérequis

- Python 3.12 ou version compatible.
- Un compte AWS.
- Un accès à AWS Lambda et API Gateway.
- Postman pour tester les requêtes.

### Tester l'API

1. Ouvrir Postman.
2. Saisir l'URL de l'API.
3. Sélectionner la méthode HTTP souhaitée.
4. Pour POST, PUT et DELETE, renseigner le corps de la requête au format JSON.
5. Envoyer la requête et consulter la réponse.

## 9. Limitation connue

Les données sont stockées directement en mémoire dans la fonction Lambda. Elles ne sont donc pas persistantes : elles peuvent être réinitialisées entre différentes exécutions ou instances.

Dans une application réelle, une base de données serait préférable pour conserver durablement les informations.

## 10. Auteur et dépôt

Projet réalisé dans le cadre d'un exercice pratique sur les services AWS.

Le code source et la définition de l'API sont disponibles dans ce dépôt GitHub.
