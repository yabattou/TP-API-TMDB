# TP Web - Utilisation de l'API TMDB

## Présentation

Ce TP a pour objectif de découvrir l'utilisation des API REST à l'aide de Postman et de l'API The Movie Database (TMDB).

## Outils utilisés

- Postman
- API REST TMDB v3
- JSON
- GitHub

## Exercices réalisés

| Exercice | Description | Endpoint |
|---|---|---|
| 1.1 | Recherche d'un film par titre | GET /search/movie |
| 1.2 | Recherche avec plusieurs filtres | GET /discover/movie |
| 2 | Détails d'un film | GET /movie/27205 |
| 3 | Recherche d'un acteur | GET /search/person |
| 4 | Filmographie d'un acteur | GET /person/6193/movie_credits |
| 5 | Recherche des 30 films populaires | GET /movie/popular |
| 6 | Comparaison des notes des films | GET /movie/{id} |
| 7 | Publication de la documentation | Postman Documentation |

## Exercice 6 - Comparaison des notes

L'acteur sélectionné est Leonardo DiCaprio, dont l'identifiant TMDB est 6193.

Les films sélectionnés sont :

- Inception
- Shutter Island
- Les Infiltrés
- Le Loup de Wall Street
- Titanic

La comparaison repose sur le champ `vote_average` retourné par l'API TMDB.

## Exercice 7 - Documentation publique

La documentation a été générée et publiée avec Postman.

Lien : https://documenter.getpostman.com/view/60821583/2sBYPy1Wmm

## Utilisation de la collection

1. Télécharger le fichier JSON disponible dans ce dépôt.
2. Importer la collection dans Postman.
3. Renseigner sa propre clé API TMDB dans la variable `api_key`.
4. Exécuter les requêtes.

## Conclusion

Ce TP permet de comprendre le fonctionnement des API REST, des requêtes HTTP GET, de l'authentification par clé API, des paramètres de recherche, de la pagination et des réponses au format JSON.
