# FestiMob (FestiJeux)

FestiMob is an Android app written in **Kotlin** with **Jetpack Compose**.
It's the mobile companion of the FestiJeux board-game festival platform: it lets
volunteers, organizers and admins browse games, manage publishers (éditeurs),
festivals, zones and reservations from their phone.

The app talks to a remote REST API. The base URL is configured locally in
`local.properties` (gitignored) — see [Getting started](#getting-started).

---

## Table of contents

1. [Tech stack](#tech-stack)
2. [Features](#features)
3. [Project structure](#project-structure)
4. [My contribution](#my-contribution)
5. [Getting started](#getting-started)
6. [Roles & access](#roles--access)
7. [API endpoints used](#api-endpoints-used)
8. [Notes & limitations](#notes--limitations)

---

## Tech stack

| Layer | Library |
|---|---|
| Language | Kotlin (JVM target 11) |
| UI | Jetpack Compose + Material 3 |
| Navigation | `androidx.navigation3` (NavDisplay + back stack) |
| Architecture | MVVM (`ViewModel` + `StateFlow` / Compose state) |
| Networking | Retrofit 2 + OkHttp (cookie-based session) |
| JSON | `kotlinx.serialization` |
| Local cache | Room (KSP) |
| Preferences | DataStore Preferences |
| Images | Coil for Compose |
| Min / target SDK | 24 / 36 |

---

## Features

- **Authentication** — login, register, logout (session cookies kept by a custom `CookieJar`).
- **Role-based navigation** — drawer entries appear only if the logged-in user has the right role (volunteer, super-organizer, admin…).
- **Editors (éditeurs)** — list, grid/linear toggle, add, view details.
- **Festivals** — list, add, edit, delete, view details.
- **Zones / Zone plans** — browse zones attached to festivals.
- **Reservations** — list, add, edit, delete, attach games.
- **Games (jeux)** — grid of game cards with cover image, age & mechanism filters, add-game dialog, detail popup.
- **Admin panel** — manage users, change role, delete user.

---

## Project structure

```text
app/src/main/java/com/example/festimob/
├── MainActivity.kt                 # entry point, sets up theme + navigation
├── FestiMobApplication.kt          # Application class, holds the AppContainer
│
├── data/
│   └── api/
│       ├── APIService.kt           # all Retrofit endpoints
│       ├── RetrofitInstance.kt     # OkHttp + CookieJar + Retrofit setup
│       ├── AppContainer.kt         # manual DI for repositories
│       ├── ApplicationDataBase.kt  # Room database
│       ├── UserPreferencesRepository.kt
│       ├── admin/    (login, register, logout, user role / delete)
│       ├── editor/   (Editor, EditorDao, repositories…)
│       ├── festival/ (Festival, FestivalDao, repositories…)
│       ├── games/    (Game, JeuDto, GameAgeCategory, OnlineGamesRepository…)
│       ├── reservation/
│       ├── user/
│       └── zone/
│
└── ui/
    ├── navigation/    # SmallNavigation + Destination sealed class
    ├── auth/          # LoginScreen + RegisterScreen + ViewModels
    ├── admin/         # AdminScreen
    ├── editor/        # EditorScreen, EditorDetailsScreen, EditorFormScreen + VMs
    ├── festival/      # FestivalListScreen, DetailsScreen, EntryScreen + VMs
    ├── games/         # GamesScreen + GamesViewModel
    ├── home/          # HomeScreen
    ├── reservation/   # ReservationList / Detail / Form + VM
    ├── zoneplan/      # ZonePlanListScreen + VM
    ├── screens/       # AccueilScreen
    └── theme/         # Color, Theme, Type
```

---

## My contribution

I was responsible for the **Games** module of the app. Concretely:

### 1. Games screen (`ui/games/GamesScreen.kt`)
- A `Scaffold` with a 3-column `LazyVerticalGrid` of game cards.
- Each `GameCard` shows the cover image (via Coil's `AsyncImage`) or a placeholder, plus the game's name.
- Tapping a card opens a `GameDetailDialog` with the full description (players, age, time, mechanisms, author, prototype flag…).
- A `FloatingActionButton` opens an `AddGameDialog` to create a new game.
- A `Refresh` icon button re-fetches the list with the current filters.

### 2. Filtering games
- Two `ExposedDropdownMenuBox` filters: **Age group** and **Mechanisms**.
- Age groups (`Kids`, `Teenagers`, `Adults`) are computed from the API field `age_min` in `GameAgeCategory.kt`:
  - `Kids` → `age_min < 12`
  - `Teenagers` → `12 ≤ age_min ≤ 18`
  - `Adults` → `age_min > 18`
- Mechanism options are loaded from `GET api/mecanisms/all` once when the screen opens.
- Both filters are applied in memory in `OnlineGamesRepository.getGames(...)` after fetching `GET api/jeux/all`.
- An optional `editionId` (`id_e`) scope lets the same screen be reused later to show only games tied to a specific festival edition.

### 3. Adding a game (as the editor)
- The `AddGameDialog` collects: name (required), description (optional), `editeurId` (required) and an optional `id_e`.
- Submission goes through `GamesViewModel.createGame(...)` which calls
  `POST api/editeurs/{editeurId}/jeux` via `OnlineGamesRepository.createGame(...)`.
- After success, the list is reloaded with the same filters and the dialog closes.
- HTTP errors are translated to friendly messages (401/403 = not allowed, 404 = wrong éditeur id, etc.).

### Files I touched for this feature
- `ui/games/GamesScreen.kt`
- `ui/games/GamesViewModel.kt`
- `data/api/games/Game.kt`
- `data/api/games/GameAgeCategory.kt`
- `data/api/games/GamesRepository.kt`
- `data/api/games/OnlineGamesRepository.kt`
- `data/api/games/JeuDto.kt`
- Endpoints added in `data/api/APIService.kt`:
  - `GET api/jeux/all`
  - `GET api/mecanisms/all`
  - `POST api/editeurs/{editeurId}/jeux`

---

## Getting started

### Requirements
- Android Studio **Ladybug** (or newer), with the Kotlin plugin.
- JDK 17+ (the build itself targets JVM 11).
- An Android device or emulator running **API 24** (Android 7.0) or above.
- Internet access — the app talks to a remote API.

### Run it locally

```bash
git clone https://github.com/4lxss/FestiMob.git
cd FestiMob
```

```bash
git clone https://github.com/4lxss/FestiMob.git
cd FestiMob
cp local.properties.example local.properties
```

Edit `local.properties` and set `API_BASE_URL` to your API base URL (must end
with `/`). The example file shows the school environment URL.

Then open the project in Android Studio:

1. **File → Open…** and select the `FestiMob` folder.
2. Let Gradle sync (it will download all dependencies declared in `gradle/libs.versions.toml`).
3. Pick a device / emulator.
4. Click **Run ▶** (the `app` configuration).

Or from the command line:

```bash
./gradlew :app:assembleDebug          # build the debug APK
./gradlew :app:installDebug           # install on a connected device
```

The API base URL is **not** committed to git. Copy `local.properties.example`
to `local.properties` before building. There are no API keys or
`google-services.json` files required — authentication uses session cookies
after login.

---

## Roles & access

The app has 4 roles (see `data/api/user/RoleEnum.kt` and the navigation drawer):

| Role | Can access |
|---|---|
| `VOLUNTEER` | Editors, Games, Zones, Home |
| `SUPER_ORGANIZER` | + Festivals |
| `ADMIN` | + Admin panel (manage users) |
| (none / not logged in) | Home + Login + Register |

The drawer entries and the screens themselves both check the role, so an
unauthorized destination will show "Accès refusé" instead of crashing.

---

## API endpoints used

Defined in `data/api/APIService.kt`. A few examples:

```
GET    api/jeux/all
GET    api/mecanisms/all
POST   api/editeurs/{editeurId}/jeux

GET    api/editeurs/all
POST   api/editeurs/add
GET    api/editeurs/{id}

GET    api/festivals/all
POST   api/festivals/add
PUT    api/festivals/update-full
POST   api/festivals/deleteone

GET    api/zoneTarif/getzones
POST   api/ZoneTarif/add
GET    api/zonePlan/all

POST   api/auth/login
POST   api/auth/logout
POST   api/auth/register
GET    api/auth/whoami

GET    api/admin/users
PATCH  api/admin/users/{id}/role
DELETE api/admin/users/{id}

GET    api/festivals/{id}/reservations/all
POST   api/festivals/{id}/reservations/add
PUT    api/festivals/{id}/reservation/{id_r}/edit
POST   api/festivals/{id}/reservation/{id_r}/delete
POST   api/festivals/{id}/reservations/{id_r}/addgames

GET    api/festivals/{id}/logs/all
POST   api/festivals/{id}/logs/add
```

Sessions are kept via cookies — see the custom `CookieJar` in
`RetrofitInstance.kt`. After a successful login, every subsequent request
automatically carries the session cookie.

---

## Notes & limitations

- The API base URL lives in `local.properties` (`API_BASE_URL`) and is injected at
  build time via `BuildConfig.BASE_URL`. Use `local.properties.example` as a template.
- Filtering for games is done **client-side** for now, after `GET api/jeux/all`.
  That's fine while the dataset is small; if it grows we'd push the filter to the API.
- When adding a game, the user must type a valid `éditeur` id by hand — a future
  improvement would be to pick the éditeur from a list.
