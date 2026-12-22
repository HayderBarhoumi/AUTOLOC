# Notes sur la couche Service, l'IoC et l'Injection de Dépendances (Atelier 4)

## A. Modes d'injection comparés

| Critère | Injection par Constructeur | Injection par Attribut (`@Autowired` sur champ) |
| :--- | :--- | :--- |
| **Champ `final` possible ?** | **Oui**, le champ est initialisé à l'instanciation, garantissant l'immuabilité de la référence. | **Non**, le champ ne peut pas être `final` car Spring l'injecte par réflexion après l'appel du constructeur. |
| **Dépendance visible dans la signature ?** | **Oui**, elle figure explicitement dans les paramètres du constructeur (contrat transparent). | **Non**, la dépendance est cachée à l'intérieur de la classe et n'apparaît pas dans l'API publique. |
| **Utilisation hors conteneur sans dépendance `null` ?** | **Oui**, il est impossible de faire un `new Service(null)` sans s'en apercevoir ; on peut passer des mocks directement lors des tests unitaires. | **Non**, instancier la classe avec `new Service()` laisse le champ à `null`, provoquant un `NullPointerException` à l'exécution si le conteneur n'est pas actif. |
| **Signalé par SonarQube for IDE ?** | **Non**, c'est la bonne pratique recommandée. | **Oui**, déclenche la règle SonarQube **S6813** (*"Field dependency injection should be avoided"*). |

---

## B. Services de l'application AutoLoc

| Service | Dépendances injectées | Mode | Justification |
| :--- | :--- | :--- | :--- |
| **ContratServiceImpl** | `IContratRepository` | Constructeur (`@RequiredArgsConstructor`) | Gère le cycle de vie des contrats, valide le montant total non négatif et s'assure de l'absence d'ID à la création. |
| **AgenceServiceImpl** | `IAgenceRepository` | Constructeur (`@RequiredArgsConstructor`) | Centralise les opérations sur les agences avec validation de l'attribut obligatoire `nom`. |
| **EmployeServiceImpl** | `IEmployeRepository` | Constructeur (`@RequiredArgsConstructor`) | Gestion des employés avec contrôle de validité des attributs obligatoires `nom` et `role`. |
| **VehiculeServiceImpl** | `IVehiculeRepository` | Constructeur (`@RequiredArgsConstructor`) | Gestion de la flotte et contrôle de la non-négativité des attributs numériques (tarif journalier). |
| **EquipementServiceImpl** | `IEquipementRepository` | Constructeur (`@RequiredArgsConstructor`) | Gestion du catalogue d'équipements avec validation du libellé obligatoire. |
| **ClientServiceImpl** | `IClientRepository` | Constructeur (`@RequiredArgsConstructor`) | Assure la cohérence des clients en validant les données d'identification (`nom` et `email`). |
| **ReservationServiceImpl** | `IReservationRepository` | Constructeur (`@RequiredArgsConstructor`) | Gestion des réservations et validation chronologique (`dateFin` postérieure ou égale à `dateDebut`). |
| **PaiementServiceImpl** | `IPaiementRepository` | Constructeur (`@RequiredArgsConstructor`) | **Service en lecture seule** (`findById`, `findAll`) : les ajouts et modifications de paiements sont gérés exclusivement via le Contrat. |
| **MaintenanceServiceImpl** | `IMaintenanceRepository` | Constructeur (`@RequiredArgsConstructor`) | Gestion des opérations d'entretien avec vérification de la cohérence temporelle des dates. |

---

## C. Diagnostic des messages d'erreur du conteneur Spring

### Message 1
```text
Parameter 0 of constructor in tn.esprit.autoloc.web.controller.ContratController
required a bean of type 'tn.esprit.autoloc.service.IContratService' that could not be found.
```
- **Deux causes les plus probables côté `ContratServiceImpl`** :
  1. **Annotation manquante** : L'implémentation `ContratServiceImpl` n'a pas été annotée avec `@Service` (ou `@Component`), le composant n'est donc pas identifié comme un bean Spring.
  2. **Package hors du périmètre de scan** : La classe `ContratServiceImpl` a été placée dans un package qui ne descend pas du package racine (`tn.esprit.autoloc`), échappant ainsi au component scanning de `@SpringBootApplication`.
- **Correction** : Ajouter l'annotation `@Service` sur `ContratServiceImpl` et s'assurer qu'elle se trouve dans `tn.esprit.autoloc.service`.

### Message 2
```text
Parameter 0 of constructor in tn.esprit.autoloc.web.controller.NotificationController
required a single bean, but 2 were found: emailNotificateur, smsNotificateur
```
- **Correction 1 (`@Primary`)** : Poser l'annotation `@Primary` directement sur la classe de l'implémentation par défaut (ex. sur `@Service @Primary public class EmailNotificateur ...`). Spring choisira ce bean en priorité s'il n'y a pas d'autre précision.
- **Correction 2 (`@Qualifier`)** : Poser l'annotation `@Qualifier("emailNotificateur")` (ou `@Qualifier("smsNotificateur")`) au point d'injection, c'est-à-dire directement sur le paramètre du constructeur du contrôleur :
  ```java
  public NotificationController(@Qualifier("emailNotificateur") INotificateur notificateur) { ... }
  ```

### Message 3
```text
The dependencies of some of the beans in the application context form a cycle:
clientServiceImpl -> reservationServiceImpl -> clientServiceImpl
```
- **Pourquoi l'injection par constructeur rend-elle ce cycle impossible à contourner ?**
  Pour instancier `ClientServiceImpl`, Spring doit d'abord instancier `ReservationServiceImpl`. Mais pour instancier `ReservationServiceImpl`, Spring a besoin de `ClientServiceImpl`. Aucun des deux constructeurs ne peut terminer son exécution pour fournir une instance à l'autre. Le graphe de dépendances présente une dépendance circulaire stricte que le conteneur ne peut pas résoudre.
- **Piste de conception pour supprimer le cycle** :
  1. **Extraire la responsabilité commune** dans un troisième service intermédiaire (ex. `ClientReservationOrchestrator` ou `ReservationValidationService`) dont dépendront les deux services.
  2. Faire communiquer les services via des événements applicatifs Spring (`ApplicationEventPublisher` / `@EventListener`).
  3. Ne faire dépendre chaque service que de ses propres repositories sans dépendance directe entre services frères.

---

## D. Anomalies SonarQube for IDE

| Règle SonarQube | Explication | Correction apportée |
| :--- | :--- | :--- |
| **java:S6813**<br>*(Field dependency injection should be avoided)* | L'injection par attribut via `@Autowired` sur un champ empêche de rendre le champ `final`, masque les dépendances et complique l'instanciation manuelle lors des tests unitaires hors conteneur Spring. | Remplacement par l'injection par constructeur avec des champs `private final` et génération automatique du constructeur via `@RequiredArgsConstructor` de Lombok. |
| **java:S112**<br>*(Generic exceptions should never be thrown)* | Lever des exceptions génériques telles que `RuntimeException` ou `Exception` ne fournit aucune information métier exploitable aux couches supérieures et empêche un traitement d'erreur ciblé. | Remplacement par l'exception métier spécifique `ResourceNotFoundException` qui encapsule le nom de la ressource et l'identifiant recherché. |
| **java:S106 / Dead Code**<br>*(Standard outputs should not be used)* | Utilisation d'instructions `System.out.println` ou présence de classes inutilisées/squelettes générées par défaut (comme `Main.java` avec du code mort). | Nettoyage des classes mortes (`Main.java`, contrôleurs anticipés non conformes), utilisation stricte du logger Hibernate/Spring Boot et respect des conventions Clean Code. |

---

## E. Questions de compréhension

### 1. Où est le `new` de `ContratServiceImpl` et qui l'exécute ?
Il n'y a aucun appel manuel à `new ContratServiceImpl(...)` dans le code source de l'application. C'est le conteneur Spring IoC (`ApplicationContext`) qui instancie la classe par introspection/réflexion lors de la phase d'instanciation des beans au démarrage de l'application, en résolvant et en lui passant la dépendance `IContratRepository`.

### 2. Pourquoi un contrôleur dépendra-t-il de `IContratService` et non de `ContratServiceImpl` ?
Pour respecter le principe d'inversion des dépendances (DIP des principes SOLID) : les modules de haut niveau ne doivent pas dépendre des modules de bas niveau, mais d'abstractions. Cela permet de substituer l'implémentation (par exemple pour un mock lors de tests, ou une implémentation alternative avec mise en cache) sans impacter ni modifier le code du contrôleur.

### 3. Pourquoi un service singleton doit-il rester sans état ? Donner un exemple de bug.
Un bean en scope singleton n'existe qu'en un seul exemplaire partagé entre toutes les requêtes et tous les threads exécutés simultanément par le serveur web (Tomcat).
- **Exemple de bug** : Si un service possède un attribut `private Long idContratEnCours;`, lorsqu'un utilisateur A appelle une méthode qui assigne `idContratEnCours = 10`, et qu'un utilisateur B appelle quasi-simultanément la même méthode avec `idContratEnCours = 20`, l'utilisateur A risque d'effectuer sa validation ou son enregistrement avec l'identifiant 20 de l'utilisateur B (condition de course / violation d'isolation des threads).

### 4. Pourquoi `update` charge-t-il l'entité existante avant d'appeler `save` au lieu de lui passer directement l'objet reçu ?
Appeler directement `save(entiteRecue)` écraserait toutes les colonnes en base avec les valeurs reçues (y compris les champs `null` non fournis dans la requête). De plus, pour les entités ayant des associations avec `cascade = CascadeType.ALL` et `orphanRemoval = true` (comme les `paiements` d'un contrat), un objet incomplet viderait la collection et supprimerait tous les paiements associés en base de données. Charger l'existant permet de maîtriser précisément les attributs modifiables et de préserver l'état et les associations de l'entité.

### 5. Différence entre `@Component` et `@Bean` ? Entre `@Primary` et `@Qualifier` ? Pourquoi `IPaiementService` n'expose-t-il ni création, ni modification, ni suppression ?
- **`@Component` vs `@Bean`** :
  - `@Component` (et ses spécialisations `@Service`, `@Repository`, `@Controller`) s'applique au niveau d'une classe pour demander au conteneur de scanner et d'instancier automatiquement cette classe.
  - `@Bean` s'applique au niveau d'une méthode au sein d'une classe annotée `@Configuration`. Elle est utilisée pour instancier explicitement des classes que nous ne pouvons pas annoter directement (classes issues de bibliothèques tierces, JDK, configurations sur mesure).
- **`@Primary` vs `@Qualifier`** :
  - `@Primary` se place sur la classe d'implémentation pour définir le bean favori par défaut en cas d'ambiguïté de type.
  - `@Qualifier("nomDuBean")` se place au point d'injection (constructeur/paramètre) pour sélectionner explicitement et précisément le bean souhaité par son identifiant.
- **Pourquoi `IPaiementService` est en lecture seule ?**
  Selon les règles métier d'AutoLoc, un paiement est intrinsèquement rattaché à un contrat. La création, la modification ou l'annulation d'un paiement modifie l'état financier du contrat et doit être pilotée par l'agrégat `Contrat` (et son service) pour préserver la cohérence des transactions et le respect des règles comptables.
