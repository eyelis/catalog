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

- Un filtre absent : aucun critère supplémentaire.
- Un filtre renseigné sans correspondance : aucun résultat.

Ne jamais transformer silencieusement un filtre sans correspondance en absence de filtre.

## 4. Extraire la résolution des filtres métier

Le repository ne doit pas contenir de logique métier complexe de résolution des filtres.

Dans `DataJdbcFixedContentRepository`, extraire notamment la résolution des codes de langue actuellement réalisée à partir de `LanguageCode.values()`.

Introduire un composant dédié uniquement si cela améliore réellement la lisibilité et la testabilité, par exemple `LanguageFilterResolver`.

Préserver strictement le comportement existant :

- Filtre de langue absent.
- Recherche partielle.
- Recherche insensible à la casse.
- Correspondance avec plusieurs langues.
- Aucune langue correspondante : résultat paginé vide.

Ne pas introduire de dépendance Spring Data JDBC dans les composants métier chargés de résoudre ces valeurs.

## 5. Simplifier le mapping des résultats

Supprimer les transformations manuelles répétitives des résultats paginés.

Utiliser `Page.map()` côté infrastructure ou introduire une méthode générique :

```java
public <R> PaginatedResult<R> map(
    Function<? super T, ? extends R> mapper
)
```

Préserver les métadonnées de pagination et le nombre total de résultats lors du mapping.

Éviter les conversions numériques susceptibles de provoquer un dépassement de capacité. Préserver la compatibilité des contrats existants.

## 6. Implémentation cible du repository

Tendre vers une implémentation similaire à celle-ci :

```java
@Transactional(readOnly = true)
public PaginatedResult<FixedContent> findAllPaginated(
        PaginationRequest pagination,
        FixedContentFilter filter) {

    var languages = languageFilterResolver
        .resolve(filter.language());

    if (languages.isNoMatch()) {
        return PaginatedResult.empty();
    }

    Criteria criteria = JdbcCriteriaBuilder.create()
        .eq(STATUS_PROPERTY, STATUS_ACTIVE)
        .containsIgnoreCase(
            ENTITY_NAME_PROPERTY, filter.entity())
        .containsIgnoreCase(
            CONTENT_TYPE_PROPERTY, filter.contentType())
        .inIfPresent(
            LANGUAGE_CODE_PROPERTY, languages.codes())
        .build();

    return paginationSupport.findPage(
            criteria,
            FixedContentJdbc.class,
            pagination,
            PAGINATION_CONFIG)
        .map(this::toDomain);
}
```

Cet exemple est indicatif. Adapter l'implémentation aux abstractions et conventions existantes du projet, notamment pour la résolution des langues et la gestion de la casse.

## 7. Mutualisation dans shared

Respecter l'architecture existante et la séparation des responsabilités.

Organisation indicative :

```text
shared/
  application/
    pagination/
      PaginationRequest.java
      PaginatedResult.java
      SortOrder.java

  infrastructure/
    persistence/
      jdbc/
        JdbcPaginationSupport.java
        JdbcPaginationConfig.java
        JdbcCriteriaBuilder.java
```

Les composants génériques doivent être réutilisables par plusieurs modules disposant d'attributs et de critères de filtrage différents.

Les filtres spécifiques, les configurations de tri et les règles métier doivent rester dans leurs modules respectifs.

Ne pas créer de dépendance de `shared` vers les modules métier.

Réutiliser les composants existants plutôt que créer des abstractions concurrentes.

## 8. Compatibilité SQL Server

Vérifier particulièrement :

- La compatibilité des requêtes générées avec SQL Server.
- La pagination avec `OFFSET/FETCH`.
- La stabilité du tri entre les pages.
- La gestion des propriétés Java et leur mapping vers les colonnes SQL.
- La cohérence des critères entre les requêtes de sélection et de comptage.
- L'utilisation de paramètres SQL sécurisés.
- La gestion des caractères spéciaux de `LIKE`, notamment `%`, `_` et `[`.
- La gestion de la casse selon la collation SQL Server.
- L'absence de dégradation significative des performances.

Ne pas introduire systématiquement des fonctions `LOWER()` ou `UPPER()` si la collation existante permet déjà de répondre au besoin.

Préserver la sémantique actuelle des recherches.

## 9. Généralisation aux autres modules

Identifier les repositories utilisant des mécanismes similaires de pagination et de filtrage.

Les faire bénéficier des composants mutualisés lorsque leurs comportements sont compatibles.

Supprimer les duplications devenues inutiles après migration.

Ne pas modifier les fonctionnalités sans rapport avec ce refactoring.

## 10. Tests et non-régression

Avant le refactoring, exécuter les tests existants afin d'établir un état de référence.

Après le refactoring, compléter et exécuter les tests unitaires, d'intégration et de non-régression.

Couvrir notamment :

- Pagination sans filtre.
- Pagination avec un ou plusieurs filtres.
- Première page, dernière page et page hors limites.
- Résultat vide.
- Paramètres de pagination invalides.
- Tri ascendant et descendant.
- Tri stable en présence de valeurs identiques.
- Propriété de tri non autorisée.
- Filtres nuls, vides ou blancs.
- Recherche insensible à la casse.
- Caractères spéciaux dans les filtres.
- Filtrage sur une ou plusieurs langues.
- Langue sans correspondance.
- Cohérence du nombre total de résultats.
- Conservation des métadonnées après mapping.
- Compatibilité des contrats REST existants.

Utiliser les tests d'intégration SQL Server existants lorsque disponibles. Ne pas considérer une validation sur H2 comme une preuve suffisante de compatibilité SQL Server.

Ne pas supprimer, désactiver ou affaiblir les tests existants pour faire passer le refactoring.

Corriger les régressions introduites avant de terminer.

## 11. Contraintes

- Respecter les principes SOLID, DRY, KISS et YAGNI.
- Respecter l'architecture et les conventions existantes.
- Ne pas introduire de nouvelle dépendance.
- Ne pas modifier le schéma de base de données.
- Ne pas modifier les contrats REST.
- Ne pas modifier les règles métier existantes.
- Ne pas introduire de repository générique complexe ou de hiérarchie d'héritage inutile.
- Privilégier la composition.
- Éviter les abstractions prématurées.
- Ne pas masquer les erreurs ou les comportements non supportés.

## 12. Livrables attendus

Réaliser directement le refactoring dans le code. Ne pas se limiter à une proposition ou à un plan d'implémentation.

À la fin, fournir un rapport synthétique contenant :

- Les composants créés, modifiés et supprimés.
- Les responsabilités mutualisées dans `shared`.
- Les repositories migrés.
- Un exemple avant/après représentatif.
- Les éventuelles décisions techniques prises.
- Les résultats des tests avant et après refactoring.
- Les éventuelles anomalies préexistantes.
- Les limitations ou points de vigilance restants.

Le refactoring est considéré comme terminé lorsque les repositories sont significativement simplifiés, les composants partagés sont effectivement réutilisables et aucune régression introduite n'est détectée par les tests exécutés.

Procéder directement à l'implémentation et à l'exécution des tests.
