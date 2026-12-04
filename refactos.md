# Refactoring Spring Data JDBC — Filtrage dynamique, pagination et tri

## 1. Contexte technique

Le module Catalog utilise actuellement :

- Spring Boot 4.
- Spring Data JDBC 4.
- Microsoft SQL Server.
- Une architecture hexagonale.
- Des repositories définis sous forme de ports applicatifs et implémentés dans la couche infrastructure.
- Des requêtes SQL natives pour certains traitements complexes.

Le choix de Spring Data JDBC est volontaire afin de conserver la maîtrise des requêtes SQL et d'éviter les problématiques liées à Hibernate et aux ORM du legacy.

La méthode `findAllPaginated` de `DataJdbcFixedContentRepository` présente actuellement une verbosité importante liée à la construction dynamique des filtres, à la pagination, au tri, au comptage et au mapping.

## 2. Objectifs du refactoring

Refactorer cette implémentation en privilégiant les abstractions natives de Spring Data JDBC 4 afin de :

- Réduire la verbosité du code.
- Réduire la complexité cyclomatique.
- Supprimer les constructions SQL manuelles lorsqu'elles ne sont pas nécessaires.
- Éliminer la duplication du code technique.
- Réduire les risques d'erreurs et de régressions.
- Améliorer la lisibilité et la maintenabilité.
- Garantir la cohérence entre les résultats filtrés et leur comptage.
- Standardiser la gestion de la pagination, du filtrage et du tri.
- Faciliter l'ajout de nouveaux filtres.
- Respecter les principes SOLID, DRY, KISS et YAGNI.

Le refactoring ne doit introduire aucune modification fonctionnelle non explicitement validée.

## 3. Phase 1 — Audit de l'existant

Avant toute modification, analyser :

- `DataJdbcFixedContentRepository`.
- `FixedContentRepository`.
- `FixedContentJdbc`.
- `PaginatedFixedContent`.
- `InMemoryFixedContentRepository`.
- Les objets de filtrage existants.
- Les objets de pagination et de tri existants.
- Les mappers existants.
- Les use cases consommateurs du repository.
- Les contrôleurs et contrats REST concernés.
- Les tests unitaires, d'intégration et d'acceptation existants.
- Les conventions architecturales du projet.
- Les modifications éventuellement déjà présentes dans le working tree.

Identifier précisément :

- Les règles de filtrage métier.
- Les filtres obligatoires et optionnels.
- La gestion des valeurs nulles, vides ou composées d'espaces.
- La gestion de la casse et des accents.
- La résolution des codes de langue via `LanguageCode`.
- Le comportement lorsqu'aucune langue ne correspond.
- Les règles de tri par défaut.
- Les colonnes autor
