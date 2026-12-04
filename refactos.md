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
- Les colonnes autorisées pour le tri.
- Les conventions de pagination.
- Les règles de comptage.
- Les particularités SQL Server.
- Les éventuels problèmes de performance.

Identifier également les autres repositories présentant une implémentation similaire, sans les modifier à ce stade.

Produire une synthèse de l'existant avant de proposer la solution.

## 4. Phase 2 — Vérification des API Spring Data JDBC 4

Vérifier les versions réellement utilisées dans le projet à partir du `pom.xml` et des dépendances résolues.

S'appuyer sur la documentation officielle correspondant exactement à ces versions.

Privilégier les composants suivants :

- `org.springframework.data.relational.core.query.Criteria`
- `org.springframework.data.relational.core.query.Query`
- `org.springframework.data.jdbc.core.JdbcAggregateTemplate`
- `org.springframework.data.domain.Page`
- `org.springframework.data.domain.Pageable`
- `org.springframework.data.domain.PageRequest`
- `org.springframework.data.domain.Sort`
- `org.springframework.data.support.PageableExecutionUtils`

Ne pas utiliser les méthodes dépréciées de `JdbcAggregateTemplate`, notamment les surcharges retournant directement un `Page` avec un paramètre `Pageable`, si leur dépréciation est confirmée dans la version utilisée.

Privilégier :

- `findAll(Query, Class)`
- `count(Query, Class)`
- `Query.with(Pageable)`
- `PageableExecutionUtils.getPage(...)`

Vérifier les signatures, les types de retour et les comportements réels de ces API.

Ne pas inventer d'API ou utiliser des méthodes provenant de Spring Data JPA.

## 5. Phase 3 — Refactoring des filtres dynamiques

Remplacer, lorsque cela est possible, la construction manuelle des clauses SQL par `Criteria`.

Supprimer progressivement :

- Les `StringBuilder` utilisés pour construire les clauses `WHERE`.
- Les concaténations SQL dynamiques.
- Les `HashMap` de paramètres SQL devenues inutiles.
- Les conditions SQL dupliquées.
- Les mécanismes manuels de binding déjà pris en charge par Spring Data JDBC.

Isoler la construction des critères dans une méthode dédiée, lisible et testable.

Exemple de structure cible :

```java
private Criteria buildCriteria(FixedContentFilter filter) {
    // Critères obligatoires
    // Critères optionnels
    // Résolution des langues
    // Retour du Criteria
}
```

Adapter cette structure aux objets et conventions déjà présents dans le projet.

Contraintes :

- Préserver strictement le filtre sur les contenus actifs.
- Préserver le comportement de chaque filtre existant.
- Préserver la combinaison des filtres.
- Préserver la résolution métier des langues.
- Garantir qu'une langue sans correspondance ne retourne aucun résultat.
- Ne pas générer de clause `IN` vide invalide.
- Préserver la sémantique actuelle des caractères spéciaux utilisés dans les recherches `LIKE`.
- Utiliser des paramètres bindés.
- Ne pas introduire de réflexion Java.
- Ne pas créer un DSL ou un framework de filtrage générique interne.

Privilégier un code explicite et lisible plutôt qu'une abstraction complexe destinée uniquement à supprimer quelques lignes.

## 6. Phase 4 — Mutualisation de la pagination

Étudier la création d'un composant technique réutilisable nommé, par exemple :

`JdbcPaginationSupport`

Ce composant doit rester exclusivement dans la couche infrastructure.

Ses responsabilités doivent être limitées à :

- Recevoir une requête non paginée ou des critères.
- Appliquer le `Pageable`.
- Exécuter la recherche paginée.
- Exécuter le comptage lorsque nécessaire.
- Construire le résultat `Page<T>`.

Étudier une implémentation proche de la suivante :

```java
@Component
@RequiredArgsConstructor
public class JdbcPaginationSupport {

    private final JdbcAggregateTemplate template;

    public <T> Page<T> findAll(
            Criteria criteria,
            Pageable pageable,
            Class<T> type) {

        var countQuery = Query.query(criteria);

        var dataQuery = Query.query(criteria)
            .with(pageable);

        var content = template.findAll(
            dataQuery,
            type
        );

        return PageableExecutionUtils.getPage(
            content,
            pageable,
            () -> template.count(countQuery, type)
        );
    }
}
```

Cet exemple est indicatif et doit être adapté aux signatures exactes des API disponibles.

Garantir que :

- Le SELECT et le COUNT utilisent les mêmes critères.
- La requête COUNT ne contient aucune pagination.
- La requête COUNT ne contient aucun tri inutile.
- Le comportement de `Query.with(Pageable)` est correctement maîtrisé.
- Le comptage n'est pas exécuté lorsqu'il peut être déduit de manière fiable.
- Les pages vides sont correctement gérées.
- Les pages au-delà de la dernière page sont correctement gérées.
- Les métadonnées de pagination sont exactes.
- Les éventuelles requêtes non paginées sont gérées conformément au contrat existant.

Ne pas introduire de repository générique abstrait, de hiérarchie d'héritage complexe ou de framework maison.

Privilégier la composition.

Justifier la création du composant mutualisé à partir des besoins réels identifiés lors de l'audit.

## 7. Phase 5 — Gestion du tri

Utiliser `Sort` et `Pageable` pour remplacer la construction manuelle du `ORDER BY`.

Garantir :

- La conservation du tri par défaut.
- La prise en charge des tris ascendants et descendants.
- La prise en charge des tris multiples si le contrat actuel le permet.
- La validation des propriétés de tri autorisées.
- La correspondance correcte entre les propriétés Java et les colonnes SQL.
- L'absence d'injection SQL.
- Un ordre déterministe entre les pages.

Étudier l'ajout de l'identifiant unique comme dernier critère de tri lorsque le tri demandé ne garantit pas un ordre unique.

Ne pas modifier silencieusement le comportement observable du tri existant. Documenter et soumettre à validation toute évolution nécessaire.

Éviter de transmettre directement une propriété de tri fournie par le client sans validation.

## 8. Phase 6 — Compatibilité Microsoft SQL Server

Vérifier que les requêtes générées par Spring Data JDBC sont compatibles avec Microsoft SQL Server.

Contrôler notamment :

- Le dialecte SQL Server effectivement utilisé.
- La syntaxe `OFFSET ... ROWS FETCH NEXT ... ROWS ONLY`.
- La présence d'un `ORDER BY` valide.
- Les clauses `LIKE`.
- Les clauses `IN`.
- Le mapping des enums.
- Les noms de tables et de schémas.
- Les noms de colonnes.
- Les types SQL.
- La gestion des valeurs nulles.
- Les caractères spéciaux et leur échappement.

Analyser la collation de la base et des colonnes concernées.

Ne pas supprimer automatiquement les appels à `LOWER()` ou `UPPER()` sans avoir vérifié que la collation SQL Server garantit un comportement fonctionnel équivalent.

Évaluer également :

- L'impact des recherches `LIKE '%value%'` sur les index.
- L'impact des fonctions appliquées aux colonnes.
- Le coût des requêtes COUNT.
- Les performances des pages avec un offset important.
- Le nombre réel de requêtes SQL exécutées.
- Les éventuelles lectures supplémentaires liées au chargement des agrégats Spring Data JDBC.
- Les risques de N+1.
- La cohérence entre SELECT et COUNT en présence de modifications concurrentes.

Ne pas modifier les index, le schéma de base de données, la collation ou le niveau d'isolation transactionnelle sans validation préalable.

## 9. Phase 7 — Respect de l'architecture hexagonale

Le refactoring doit rester principalement localisé dans la couche infrastructure.

Conserver :

- Le port `FixedContentRepository`.
- Le contrat `PaginatedFixedContent`.
- Les use cases existants.
- Les objets du domaine.
- Les contrats REST.
- Le comportement du repository en mémoire.
- Les conventions de mapping existantes.

Ne pas introduire dans le domaine ou les ports applicatifs de dépendances vers :

- `Criteria`
- `Query`
- `JdbcAggregateTemplate`
- `Page`
- `Pageable`
- `Sort`

Si certaines de ces dépendances existent déjà dans les ports, les signaler sans entreprendre un refactoring architectural hors périmètre.

La conversion entre les objets de pagination applicatifs et les objets Spring Data doit être réalisée dans la couche appropriée, conformément aux conventions architecturales du projet.

Toute modification du port applicatif doit être explicitement justifiée et soumise à validation.

## 10. Phase 8 — Structure cible du repository

Chercher à obtenir une méthode `findAllPaginated` courte, explicite et déclarative.

La méthode doit idéalement se limiter à :

1. Construire les critères métier.
2. Convertir les paramètres applicatifs en `Pageable`.
3. Déléguer l'exécution à `JdbcPaginationSupport`.
4. Mapper les entités JDBC vers les objets du domaine.
5. Retourner le contrat applicatif existant.

Exemple conceptuel :

```java
@Override
public PaginatedFixedContent findAllPaginated(...) {

    var criteria = buildCriteria(...);

    var pageable = buildPageable(...);

    var page = paginationSupport.findAll(
        criteria,
        pageable,
        FixedContentJdbc.class
    ).map(mapper::toDomain);

    return toPaginatedFixedContent(page);
}
```

Adapter cet exemple aux signatures et composants réellement présents.

Ne pas créer de nouvelles classes si des abstractions équivalentes existent déjà.

Ne pas déplacer artificiellement la complexité dans de multiples helpers uniquement pour réduire le nombre de lignes de la méthode principale.

## 11. Phase 9 — Tests de caractérisation et de non-régression

Avant le refactoring :

- Exécuter les tests existants.
- Enregistrer les résultats.
- Identifier les scénarios fonctionnels non couverts.
- Ajouter les tests de caractérisation nécessaires pour figer le comportement actuel.

Après le refactoring, rejouer les mêmes tests sans modifier leurs assertions fonctionnelles.

Couvrir au minimum les scénarios suivants :

### Filtrage

- Recherche sans filtre.
- Recherche avec chaque filtre individuellement.
- Combinaison de deux filtres.
- Combinaison de tous les filtres.
- Exclusion des contenus inactifs.
- Filtre null.
- Filtre vide.
- Filtre contenant uniquement des espaces.
- Recherche insensible à la casse selon le comportement existant.
- Recherche avec accents.
- Recherche avec caractères spéciaux.
- Recherche contenant `%`, `_`, `[` ou une apostrophe.
- Langue connue.
- Langue inconnue.
- Recherche correspondant à plusieurs codes de langue.
- Aucun résultat.

### Pagination

- Première page.
- Page intermédiaire.
- Dernière page complète.
- Dernière page partielle.
- Page au-delà de la dernière page.
- Taille de page égale à 1.
- Taille de page maximale autorisée.
- Paramètres de pagination invalides.
- Aucun résultat.
- Cohérence du nombre total d'éléments.
- Cohérence du nombre total de pages.
- Absence de doublons ou d'éléments manquants entre les pages sur un jeu de données stable.

### Tri

- Tri par défaut.
- Tri ascendant.
- Tri descendant.
- Tri multiple si supporté.
- Propriété de tri invalide.
- Valeurs identiques sur la colonne de tri.
- Stabilité du tri entre les pages.

### Sécurité

- Tentative d'injection SQL via un filtre.
- Tentative d'injection SQL via une propriété de tri.
- Validation des limites de pagination.

### Composant mutualisé

Si `JdbcPaginationSupport` est créé, vérifier :

- L'application correcte du `Pageable`.
- La conservation des critères entre SELECT et COUNT.
- L'absence de pagination dans le COUNT.
- Le déclenchement du COUNT lorsque nécessaire.
- L'absence de COUNT lorsqu'il peut être évité.
- La gestion des résultats vides.
- La construction correcte des métadonnées de pagination.

Privilégier les tests paramétrés JUnit 5 lorsque cela améliore la lisibilité et évite la duplication.

## 12. Phase 10 — Tests d'intégration SQL Server

Utiliser l'infrastructure de tests d'intégration existante.

Si Testcontainers SQL Server est déjà disponible, l'utiliser pour vérifier les requêtes sur le véritable moteur de base de données.

Dans le cas contraire, proposer une solution compatible avec les contraintes du projet et de l'environnement d'entreprise.

Ne pas considérer des tests H2 comme une preuve suffisante de compatibilité SQL Server.

Vérifier :

- Les requêtes SQL réellement générées.
- Les résultats fonctionnels.
- La pagination.
- Le tri.
- Le comptage.
- La collation.
- Le mapping.
- Le nombre de requêtes exécutées.
- L'absence de régression de performance significative.

Si les tests SQL Server ne peuvent pas être exécutés, signaler explicitement cette limitation.

Ne jamais déclarer une validation réussie sur la base de tests non exécutés.

## 13. Contraintes non négociables

- Aucune nouvelle dépendance sans validation.
- Aucun ajout de JPA ou Hibernate.
- Aucun ajout de jOOQ, MyBatis ou QueryDSL.
- Aucune utilisation d'API dépréciée.
- Aucun changement fonctionnel non validé.
- Aucun changement du contrat REST.
- Aucun changement du schéma SQL.
- Aucun refactoring massif hors périmètre.
- Aucun framework de persistance interne.
- Aucune abstraction prématurée.
- Aucune suppression de tests existants.
- Aucune modification artificielle des assertions pour faire passer les tests.
- Aucune désactivation des contrôles qualité.
- Aucun écrasement des modifications locales non liées à ce refactoring.

Conserver `JdbcClient` et les requêtes SQL natives pour les traitements complexes lorsque `Criteria` n'est pas adapté.

Ne pas chercher à imposer Spring Data JDBC Criteria à toutes les requêtes du module.

## 14. Critères d'acceptation

Le refactoring sera considéré comme réussi si :

- La méthode `findAllPaginated` est significativement simplifiée.
- La complexité technique globale est réduite.
- La construction manuelle du SQL a été supprimée pour les opérations prises en charge par Spring Data JDBC.
- La pagination et le comptage sont mutualisés lorsque cela est pertinent.
- Les critères métier restent explicites.
- Les contrats applicatifs sont conservés.
- Le comportement fonctionnel est identique.
- Toutes les API utilisées sont compatibles avec Spring Data JDBC 4.
- Aucune API dépréciée n'est utilisée.
- La compatibilité SQL Server est démontrée par les tests appropriés.
- Les tests existants passent.
- Les nouveaux tests de non-régression passent.
- Aucune régression significative de performance n'est constatée sur les scénarios mesurés.
- Le code respecte les conventions architecturales et les standards qualité du projet.

## 15. Livrables attendus

Produire un rapport synthétique contenant :

### Audit initial

- Description de l'implémentation actuelle.
- Problèmes identifiés.
- Risques de régression.
- Opportunités de simplification.
- Versions des dépendances vérifiées.

### Proposition technique

- Architecture cible.
- Responsabilités des composants.
- Justification des choix.
- Alternatives étudiées.
- Limites identifiées.

### Rapport d'implémentation

- Liste des fichiers créés.
- Liste des fichiers modifiés.
- Justification de chaque modification.
- Comparaison avant/après.
- Nombre de lignes de code avant/après sur le périmètre complet.
- Complexité cyclomatique avant/après si mesurable.
- Duplication supprimée.
- Exemples de requêtes SQL générées.

### Rapport de validation

- Résultats des tests avant refactoring.
- Résultats des tests après refactoring.
- Tests ajoutés.
- Résultats des tests d'intégration SQL Server.
- Comparaison du nombre de requêtes.
- Résultats des mesures de performance disponibles.
- Risques résiduels.
- Limitations et points restant à valider.

### Recommandations de généralisation

Identifier les autres repositories pouvant bénéficier de la même approche.

Ne pas les refactorer automatiquement.

Proposer un plan de généralisation progressif, repository par repository, avec validation des tests à chaque étape.

## 16. Mode opératoire obligatoire

Procéder dans l'ordre suivant :

1. Auditer le code existant.
2. Vérifier les API Spring Data JDBC 4.
3. Analyser les modifications locales déjà présentes.
4. Exécuter les tests existants.
5. Identifier les tests de caractérisation manquants.
6. Présenter la proposition de refactoring.
7. Présenter la structure cible et les fichiers impactés.
8. Attendre ma validation explicite avant toute nouvelle modification.
9. Ajouter les tests de caractérisation.
10. Implémenter le refactoring sur `DataJdbcFixedContentRepository` uniquement.
11. Exécuter les tests unitaires et d'intégration.
12. Vérifier les requêtes SQL générées.
13. Comparer les résultats avant/après.
14. Produire le rapport final.
15. Proposer la généralisation aux autres repositories.

Utiliser les statuts suivants dans le rapport :

- `READY FOR REVIEW` : audit et proposition terminés.
- `PASS` : implémentation et critères d'acceptation validés.
- `PARTIAL` : implémentation réalisée avec validations incomplètes.
- `BLOCKED` : contrainte empêchant de poursuivre.
- `FAIL` : régression ou critère d'acceptation non respecté.

Commencer uniquement par l'audit et la proposition technique.

Le succès du refactoring ne se mesure pas uniquement à la réduction du nombre de lignes, mais à la réduction réelle de la complexité, à la maintenabilité, à la fiabilité et à la préservation du comportement fonctionnel.
