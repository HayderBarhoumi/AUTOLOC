# Notes sur la couche Repository

## Choix des interfaces Spring Data JPA

| Interface | Étend | Justification |
| :--- | :--- | :--- |
| IContratRepository | `JpaRepository<Contrat, Long>` | CRUD complet, `findAll` renvoie une `List`, `saveAndFlush` disponible. |
| IAgenceRepository | `JpaRepository<Agence, Long>` | Besoin d'un accès complet avec retour de `List` et pagination potentielle. |
| IEmployeRepository | `JpaRepository<Employe, Long>` | Standardisation et méthodes complètes. |
| IVehiculeRepository | `JpaRepository<Vehicule, Long>` | L'entité centrale nécessite souvent tri, pagination et opérations en lot. |
| IEquipementRepository | `JpaRepository<Equipement, Long>` | Standardisation du projet sur l'interface la plus complète. |
| IClientRepository | `JpaRepository<Client, Long>` | Les clients peuvent être nombreux, la pagination/tri est un gros plus. |
| IReservationRepository | `JpaRepository<Reservation, Long>` | Besoin de l'implémentation complète pour des recherches complexes (par date, etc.). |
| IPaiementRepository | `JpaRepository<Paiement, Long>` | Standardisation, bien que l'accès passe en principe par le Contrat (logique métier). |
| IMaintenanceRepository | `JpaRepository<Maintenance, Long>` | Utile pour la gestion de l'historique et requêtes par lot. |

## Anomalies SonarQube for IDE

| Anomalie SonarQube for IDE | Règle / explication | Correction apportée |
| :--- | :--- | :--- |
| à compléter par l'étudiant | à compléter | à compléter |
| à compléter par l'étudiant | à compléter | à compléter |
| à compléter par l'étudiant | à compléter | à compléter |
