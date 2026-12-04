# Refactoring — Pagination et filtrage Spring Data JDBC

## Objectif

Améliorer l'implémentation actuelle de la pagination et du filtrage afin de réduire la verbosité des repositories, améliorer leur lisibilité, renforcer la maintenabilité et limiter les risques de régression.

Capitaliser sur les composants déjà présents dans `shared`, notamment `JdbcPaginationSupport` et `JdbcCriteriaFilters`.

Le projet utilise Spring Boot 4, Spring Data JDBC et SQL Server.

Ne pas introduire de nouvelle dépendance ni de framework de requêtage supplémentaire.

## 1. Simplifier les signatures des méthodes

Appliquer le pattern Parameter Object pour éviter la multiplication des paramètres primitifs dans les méthodes de recherche paginée.

Introduire ou réutiliser les objets génériques suivants dans `shared` :

- `PaginationRequest`
- `PaginatedResult<T>`
- `SortOrder`

Privilégier les `record` Java lorsque cela est pertinent.

Les critères de filtrage doivent rester spécifiques à chaque module, par exemple `FixedContentFilter`.

Signature cible indicative :

```java
PaginatedResult<FixedContent> findAllPaginated(
    PaginationRequest pagination,
    FixedContentFilter filter
);
```

Ne pas exposer les types Spring Data (`Page`, `Pageable`, `Criteria`, `Sort`) dans les ports métier ou applicatifs.

Adapter les signatures et les appelants concernés sans modifier les contrats REST existants.

## 2. Améliorer JdbcPaginationSupport

Faire évoluer le composant existant pour centraliser :

- La construction des objets `Pageable`.
- La conversion des directions de tri.
- La validation des paramètres de pagination.
- La gestion des propriétés de tri autorisées.
- La construction d'un tri déterministe.
- L'exécution des requêtes paginées.
- Le comptage des résultats.
- La construction du résultat paginé générique.

Introduire, si pertinent, un objet `JdbcPaginationConfig` permettant de définir une seule fois par repository :

- Les propriétés de tri par défaut.
- Les propriétés de tri autorisées.
- Le critère de tri unique garantissant un ordre stable.

Éviter de transmettre plusieurs fois les mêmes paramètres de configuration.

Le composant doit rester générique et indépendant des entités métier.

## 3. Introduire une API fluide de construction des Criteria

Faire évoluer `JdbcCriteriaFilters` vers un `JdbcCriteriaBuilder`, ou enrichir le composant existant si cela permet d'éviter une duplication.

L'objectif est de supprimer les réaffectations successives de `Criteria` dans les repositories.

Exemple d'utilisation cible :

```java
Criteria criteria = JdbcCriteriaBuilder.create()
    .eq("status", STATUS_ACTIVE)
    .containsIgnoreCase(
        ENTITY_NAME_PROPERTY, filter.entity())
    .containsIgnoreCase(
        CONTENT_TYPE_PROPERTY, filter.contentType())
    .build();
```

Prévoir les opérations génériques pertinentes :

- `eq`
- `eqIfPresent`
- `containsIgnoreCase`
- `startsWithIgnoreCase`
- `in`
- `inIfPresent`
- `greaterThanOrEqual`
- `lessThanOrEqual`
- `between`
- `build`

N'implémenter que les opérations réellement utiles aux modules existants. Éviter la sur-ingénierie.

Les filtres optionnels doivent gérer correctement les valeurs nulles, vides ou blanches.

Distinguer impérativement :

- Un filtre absent :
