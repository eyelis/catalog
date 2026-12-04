Refactorer directement la méthode `findAllPaginated` de `DataJdbcFixedContentRepository` en s'appuyant sur le contexte déjà analysé.

## 1. Refactoring

- Utiliser les abstractions natives de Spring Data JDBC 4 : `Criteria`, `Query`, `Pageable`, `Sort` et `JdbcAggregateTemplate`.
- Supprimer la construction manuelle des clauses SQL, des paramètres, du tri et de la pagination lorsque Spring Data JDBC prend déjà en charge ces opérations.
- Utiliser uniquement des API non dépréciées.
- Réduire la verbosité, la duplication et la complexité cyclomatique.
- Préserver strictement le comportement fonctionnel existant.
- Garantir la compatibilité avec Microsoft SQL Server.

## 2. Mutualisation dans le module `share`

Plusieurs modules utilisent les mêmes mécanismes de pagination, de tri et de filtrage dynamique, mais sur des attributs différents.

Placer les composants techniques génériques et réutilisables dans le module `share`, en respectant son organisation et les conventions architecturales existantes.

Mutualiser notamment :

- La construction et la validation du `Pageable`.
- L'exécution des requêtes paginées via un composant `JdbcPaginationSupport`.
- Le comptage optimisé via `PageableExecutionUtils`.
- La construction des critères de filtrage optionnels.
- La gestion des filtres textuels, des égalités, des listes de valeurs et des intervalles lorsque ces besoins existent.
- La gestion des valeurs nulles, vides ou composées d'espaces, selon la sémantique attendue.
- La validation et la construction du tri à partir des attributs autorisés.
- La construction des métadonnées de pagination lorsque leur contrat est commun.

Les composants de filtrage doivent être indépendants des entités et des attributs métier. Chaque module doit pouvoir fournir ses propres propriétés, valeurs, opérateurs et règles de filtrage.

Garantir que :

- Le SELECT et le COUNT utilisent exactement les mêmes critères.
- Le COUNT ne contient ni pagination ni tri inutile.
- Le COUNT est évité lorsque le total peut être déduit de manière fiable.
- Le tri est déterministe.
- Les propriétés de tri sont validées.
- Les paramètres SQL sont bindés.
- Les composants mutualisés ne contiennent aucune connaissance métier spécifique à un module.
- Le module `share` ne dépend d'aucun module métier.
- Aucune dépendance circulaire n'est introduite.

Réutiliser les abstractions déjà présentes dans `share` avant d'en créer de nouvelles.

Privilégier des composants simples, génériques, composables et indépendamment testables. Ne pas développer un framework de persistance ou un DSL de filtrage interne.

## 3. Responsabilités des repositories

Chaque repository doit uniquement rester responsable de :

- La définition de ses critères métier.
- La sélection des attributs filtrables.
- La définition des opérateurs autorisés.
- La définition des attributs de tri autorisés.
- La définition du tri par défaut.
- La délégation aux composants mutualisés de `share`.
- Le mapping vers les objets du domaine.
- La construction du résultat applicatif spécifique au module.

Préserver notamment les règles métier de résolution des langues via `LanguageCode` et le comportement lorsqu'aucune langue ne correspond.

L'ajout d'un nouveau filtre sur un attribut doit nécessiter le minimum de code spécifique, sans modifier les composants mutualisés lorsque l'opérateur est déjà supporté.

## 4. Contraintes architecturales

- Respecter l'architecture hexagonale et la modularité existante.
- Placer les composants dépendants de Spring Data JDBC dans la partie infrastructure de `share`.
- Conserver les contrats applicatifs et REST existants, notamment `PaginatedFixedContent`.
- Ne pas introduire de dépendances techniques Spring Data dans le domaine ou les ports applicatifs.
- Ne pas introduire de nouvelle dépendance Maven.
- Privilégier la composition à l'héritage.
- Respecter les principes SOLID, KISS, DRY et YAGNI.
- Éviter la réflexion Java, les abstractions prématurées et les hiérarchies complexes.
- Ne pas modifier le schéma SQL.
- Préserver les modifications locales non liées à ce refactoring.

Utiliser `DataJdbcFixedContentRepository` comme première implémentation des composants mutualisés.

Ne pas migrer automatiquement les autres repositories à ce stade, mais concevoir les composants de `share` pour qu'ils puissent être réutilisés par les autres modules sans duplication.

## 5. Tests et validation

- Exécuter les tests existants avant et après le refactoring.
- Adapter uniquement les tests techniques impactés par le changement d'implémentation.
- Ne pas modifier les assertions fonctionnelles existantes pour faire passer les tests.
- Ajouter des tests unitaires dédiés aux composants mutualisés dans `share`.
- Utiliser des tests paramétrés JUnit lorsque cela est pertinent.
- Vérifier la réutilisabilité des composants sur différents types d'entités et d'attributs.
- Couvrir les filtres individuels et combinés, les valeurs nulles et vides, les langues inconnues, la pagination, le tri, les résultats vides et la cohérence du COUNT.
- Vérifier la stabilité du tri entre les pages.
- Vérifier la sécurité des paramètres et des propriétés de tri.
- Exécuter les tests unitaires et d'intégration SQL Server.
- Vérifier les requêtes SQL générées et l'absence de requêtes supplémentaires inutiles.
- Exécuter les tests des modules dépendant de `share` afin de détecter les éventuelles régressions transverses.
- Corriger les régressions identifiées.
- Exécuter le build complet et les contrôles qualité existants.

## 6. Rapport final

Présenter une synthèse concise contenant :

- Les composants mutualisés dans `share`.
- Les responsabilités de chaque composant.
- Les fichiers créés et modifiés.
- La comparaison du code avant/après.
- La réduction de la verbosité et de la duplication.
- Un exemple d'utilisation des composants par un autre module.
- Les repositories pouvant bénéficier de cette mutualisation.
- Les résultats des tests et du build.
- Les éventuelles limitations ou régressions résiduelles.
- Le statut final : `PASS`, `PARTIAL`, `FAIL` ou `BLOCKED`.

Procéder directement au refactoring et à l'exécution des tests, sans nouvelle phase d'audit ni demande de validation intermédiaire.

L'objectif est de disposer d'un socle technique commun, simple, robuste et réutilisable par tous les modules, permettant d'implémenter des recherches dynamiques paginées avec un minimum de code spécifique et un maximum de fiabilité.
