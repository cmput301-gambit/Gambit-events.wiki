> [!TIP]
> Click any diagram to open it full size in a new tab. They're vector (SVG), so zoom with **Ctrl + scroll** (or pinch) and the text stays sharp.

*Diagrams by Noah Walters (made in draw.io).*

Notes on design patterns can be found below the UML diagrams.

## Notification

<a href="https://github.com/user-attachments/assets/3c648387-c4fc-443d-9bb5-dfecca3b7a17" target="_blank"><img width="402" alt="Notification UML diagram" src="https://github.com/user-attachments/assets/3c648387-c4fc-443d-9bb5-dfecca3b7a17" /></a>

## Reservation

<a href="https://github.com/user-attachments/assets/818e1f05-f65d-41ab-9fda-e6be760cf609" target="_blank"><img width="532" alt="Reservation UML diagram" src="https://github.com/user-attachments/assets/818e1f05-f65d-41ab-9fda-e6be760cf609" /></a>

## Message

<a href="https://github.com/user-attachments/assets/5917709c-f38c-4f10-8b14-7e645f97d66a" target="_blank"><img width="402" alt="Message UML diagram" src="https://github.com/user-attachments/assets/5917709c-f38c-4f10-8b14-7e645f97d66a" /></a>

## Rating

<a href="https://github.com/user-attachments/assets/301d9635-b3a7-4e0f-a513-f38c49521f29" target="_blank"><img width="342" alt="Rating UML diagram" src="https://github.com/user-attachments/assets/301d9635-b3a7-4e0f-a513-f38c49521f29" /></a>

## User

<a href="https://github.com/user-attachments/assets/b5d65ae3-0ad3-440c-a5d9-db49fedf3bd5" target="_blank"><img width="492" alt="User UML diagram" src="https://github.com/user-attachments/assets/b5d65ae3-0ad3-440c-a5d9-db49fedf3bd5" /></a>

## Image

<a href="https://github.com/user-attachments/assets/23f2e0a7-47f8-4157-b15f-2a6e48ed9640" target="_blank"><img width="382" alt="Image UML diagram" src="https://github.com/user-attachments/assets/23f2e0a7-47f8-4157-b15f-2a6e48ed9640" /></a>

## Campsite

<a href="https://github.com/user-attachments/assets/4102ef64-8e75-4fa6-85a5-51a1b654a5a9" target="_blank"><img width="392" alt="Campsite UML diagram" src="https://github.com/user-attachments/assets/4102ef64-8e75-4fa6-85a5-51a1b654a5a9" /></a>

## Lottery

<a href="https://github.com/user-attachments/assets/684af5d4-7d3d-4f7a-aa49-21b50c12c11a" target="_blank"><img width="962" alt="Lottery UML diagram" src="https://github.com/user-attachments/assets/684af5d4-7d3d-4f7a-aa49-21b50c12c11a" /></a>

## Repository Overview

<a href="https://github.com/user-attachments/assets/52bc25bf-dbc7-4062-9293-98542cbcc9d4" target="_blank"><img width="2322" alt="RepoOverview UML diagram" src="https://github.com/user-attachments/assets/52bc25bf-dbc7-4062-9293-98542cbcc9d4" /></a>

## Repository (General)

<a href="https://github.com/user-attachments/assets/aeeb159d-4014-4afd-80dd-17f7e43c1935" target="_blank"><img width="702" alt="RepositoryGeneral UML diagram" src="https://github.com/user-attachments/assets/aeeb159d-4014-4afd-80dd-17f7e43c1935" /></a>

## Design Patterns

Our data layer is built on two patterns that work together: the **Repository pattern** and the **Strategy pattern**. Roles on a user are handled with **composition** instead of inheritance. This section explains each one, where it shows up in the diagrams above, and why we chose it.

### At a glance

```mermaid
classDiagram
    direction LR
    class Identifiable {
        <<interface>>
        +id: String
    }
    class Repository~T~ {
        <<abstract>>
        -dataSource: DataSource~T~
        +observeAll() Flow~List~T~~
        +get(id) T?
        +add(item) T
        +update(item) T
        +delete(id)
    }
    class DataSource~T~ {
        <<interface>>
        +observeAll() Flow~List~T~~
        +get(id) T?
        +add(item)
        +update(item)
        +delete(id)
        +modify(id, change) T?
    }
    class FirestoreDataSource~T~
    class MockDataSource~T~
    class CampsiteRepository
    class LotteryRepository

    Repository <|-- CampsiteRepository
    Repository <|-- LotteryRepository
    Repository o-- "1" DataSource
    DataSource <|.. FirestoreDataSource
    DataSource <|.. MockDataSource
    Repository ..> Identifiable : T must be
    DataSource ..> Identifiable : T must be
```

```
ViewModel → XxxRepository → Repository<T> (shared rules) → DataSource
                                                            ├── MockDataSource (unit tests, previews)
                                                            └── FirestoreDataSource (the real app)
```

### 1. Repository pattern

**What it is:** a repository is the one place the rest of the app goes to get or save a certain kind of thing. Screens never talk to Firestore directly. They ask a repository.

**Real-world example:** a library front desk. You ask the desk for a book. You don't care whether it's on a shelf, in storage, or being sent over from another branch. The desk handles that for you.

**Where it is in our code and diagrams:**

- `Repository<T>` (`data/Repository.kt`, the **Repository (General)** diagram) is an abstract base class. It holds the operations every repository shares: `observeAll`, `observeWhere`, `getAll`, `getWhere`, `get`, `newId`, `add`, `update`, `delete`, `seedIfEmpty`, plus a `modify` that only subclasses can call.
- `add` refuses a blank or duplicate ID and `update` refuses an ID that doesn't exist. Both throw `IllegalArgumentException`. The blank-ID check lives in `Repository`, and both data sources run the duplicate and missing-ID checks the same way (Firestore inside a transaction), so every repository gets the same rules for free.
- Each model has its own subclass that adds the questions only that model needs (the **Repository Overview** diagram):
  - `CampsiteRepository`: `getByOwner`, `observeByOwner`
  - `LotteryRepository`: `joinWaitingList`, `leaveWaitingList`, `drawDueLotteries`
  - `ReservationRepository`: `reserve`, `cancel`, `reject`, `bookedDates`
  - `RatingRepository`, `MessageRepository`, `NotificationRepository`, `ImageRepository`, `UserRepository`
- Every repository works on a model that implements `Identifiable` (it has an `id`). The Firestore document ID **is** the item's ID and is never saved as a field.
- Each repository's `companion object` owns its own Firestore mapping (`toMap`, `fromMap`, `firestoreDataSource()`). There are no separate mapper files.

**Why we chose it:**

- ViewModels only see simple calls like `lotteryRepository.joinWaitingList(lotteryId, userId)`. They don't need to know anything about Firestore.
- Shared rules (no blank IDs, no duplicate IDs) are written once instead of eight times.
- If the storage ever changes, only the data layer changes. The UI stays the same.

### 2. Strategy pattern (the pluggable `DataSource`)

**What it is:** the strategy pattern lets you swap one way of doing a job for another without changing the code that uses it. You hand the object a "strategy" and it uses whichever one it was given.

**Real-world example:** a phone charger with swappable plugs. The charger is the same whether you clip on a North American plug or a UK plug. Only the plug changes.

**Where it is in our code and diagrams:**

- `DataSource<T>` (`data/DataSource.kt`) is an interface: the list of things any storage must be able to do (`observeAll`, `observeWhere`, `getWhere`, `getAll`, `get`, `newId`, `add`, `update`, `delete`, `modify`).
- Two classes implement it:
  - `FirestoreDataSource<T>`: the real app. Saves to and reads from a Firestore collection.
  - `MockDataSource<T>`: an in-memory list used by unit tests and Compose previews.
- `Repository<T>` takes a `DataSource<T>` in its constructor and calls it without knowing which kind it got. This is the hollow diamond with multiplicity `1` from `Repository` to `DataSource` in the Repository (General) diagram.
- `AppContainer` (`data/AppContainer.kt`) builds every repository with its Firestore data source, for example `CampsiteRepository(CampsiteRepository.firestoreDataSource())`. Tests build the same repository with `MockDataSource` instead.
- There is **no default data source**. Every test and every container line says which one it uses, so nobody accidentally hits live Firestore from a unit test.
- `modify(id) { change }` does a read, change and save in one step. On Firestore it runs inside a transaction, which is how the automatic lottery draw (02.05.01) makes sure two phones opening the app at the same time can't both draw the same lottery.

**Why we chose it:**

- **Tests never touch live Firestore.** They run fast, work offline and can't mess up the team's shared database.
- The same repository code is tested and shipped, so a passing test actually means something.
- Filters work on both: a `Filter<T>(field, value, matches)` gives Firestore a `field`/`value` to filter on the server, and gives the mock a `matches` function to filter in memory.

> **Naming note:** the CRC cards and early design notes call these `Store` / `InMemoryStore` / `FirestoreStore`. The code uses `DataSource` / `MockDataSource` / `FirestoreDataSource`. They are the same classes; the code names are current.

### 3. Composition for user roles

**What it is:** composition means building an object out of smaller parts it **has**, instead of making it a special kind of something else (inheritance).

**Real-world example:** a person's wallet. One person can carry a driver's licence, a library card and a work badge at the same time. They are still one person; they just have more cards.

**Where it is in our code and diagrams (the User diagram):**

- `User` has three optional role fields: `entrant: Entrant?`, `owner: CampsiteOwner?`, `admin: Admin?`. A role is "on" when its field isn't null (`isEntrant`, `isOwner`, `isAdmin`).
- Each role class holds the `userId` it belongs to. There is no role enum.
- The filled diamonds with `0..1` from `User` to `Entrant`, `CampsiteOwner` and `Admin` show this.
- `withOwnerRole()` / `withoutOwnerRole()` add or remove the owner role without touching the entrant or admin roles.
- In Firestore the roles are saved as booleans `isEntrant` / `isOwner` / `isAdmin` and rebuilt into role objects when read.

**Why we chose it over inheritance:**

- US 03.11.01 says an admin can also be a campsite owner and/or an entrant. With inheritance (`Admin extends User`, `Entrant extends User`) one object can only be one type, so a person with two roles would need two accounts. With composition they just have two role fields filled in.
- Gaining or losing a role is a simple update (US 03.07.01, admin removes an owner, just clears `owner`), not swapping the user for a different class.

### 4. Supporting design choices

- **`AppContainer`** is the one place repositories are created (lazily, on first use). ViewModels get their repositories through their constructor, and a `companion object Factory` pulls them from `AppContainer`. This keeps ViewModels easy to test with mock repositories.
- **`CascadeDeleter`** (`service/CascadeDeleter.kt`) handles deletes that reach across several repositories (`deleteProfile`, `removeOwner`, `deleteCampsite`, `deleteImage`). It deletes the dependents first and the main item last, so a delete that stops halfway can simply be run again. Any new model that points at a user or campsite needs a `deleteByX` on its repository and a line here.
- **MVVM:** each screen has a `XxxScreen` (Compose UI), a `XxxViewModel` (screen logic) and a `XxxUiState`. The ViewModel talks to repositories; the screen only talks to the ViewModel.

---

*Architecture and design patterns planned and written out by Muhanad Sawalha. This section was written and compiled by Claude Opus 5.5 (Anthropic), via Claude, from Muhanad's design notes, the project's CLAUDE.md and the codebase, accessed Nov 30, 2026.*
