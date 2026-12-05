# Chess Opening Trainer

A chess opening training application built with **C#, .NET, Blazor, and Stockfish**. The application allows users to study chess openings, practice opening repertoires, and analyze positions using a chess engine.

The project uses a custom C# chess implementation rather than an external chess library.

## Overview

Chess Opening Trainer is designed to help players learn and improve their opening knowledge through interactive training.

### Planned Features

- Interactive chessboard.
- Opening repertoire management.
- Guided opening lessons.
- Legal move validation.
- Move history and navigation.
- FEN position support.
- SAN move notation.
- Opening hints and explanations.
- PGN import and export.
- Training progress and statistics.
- Stockfish position analysis.
- User authentication and saved repertoires.

## Technology Stack

| Technology | Purpose |
|---|---|
| C# | Primary programming language |
| .NET | Application framework |
| Blazor Web App | Interactive user interface |
| ASP.NET Core | Application backend |
| PostgreSQL | Relational database |
| Entity Framework Core | Database access |
| Stockfish | Chess engine and position analysis |
| UCI | Communication protocol with Stockfish |
| xUnit | Automated testing |
| Docker | Containerization and deployment |

## Architecture

The solution follows a modular architecture that separates chess logic, business logic, infrastructure, and presentation.

```text
ChessOpeningTrainer/
│
├── ChessOpeningTrainer.sln
│
├── ChessOpeningTrainer.Web/
│   └── Blazor user interface
│
├── ChessOpeningTrainer.Core/
│   └── Custom chess implementation
│
├── ChessOpeningTrainer.Domain/
│   └── Application domain entities
│
├── ChessOpeningTrainer.Application/
│   └── Application services and workflows
│
├── ChessOpeningTrainer.Infrastructure/
│   └── External integrations and persistence
│
└── ChessOpeningTrainer.Tests/
    └── Automated tests
```

### Project Responsibilities

#### 1. ChessOpeningTrainer.Web

The presentation layer built with Blazor Web App using Interactive Server rendering.

Responsibilities:
- Render the interactive chessboard.
- Display opening repertoires and lessons.
- Handle user interactions.
- Display move history and chess notation.
- Communicate with application services.

#### 2. ChessOpeningTrainer.Core

The custom chess implementation.

This project is independent of Blazor, PostgreSQL, and Stockfish.

Responsibilities:
- Bitboard representation.
- Piece and square representation.
- Board state management.
- Move generation.
- Legal move validation.
- Make and unmake moves.
- FEN parsing and serialization.
- SAN notation.
- Position evaluation support.

Planned directory structure:

```text
ChessOpeningTrainer.Core/
│
├── Bitboards/
├── Board/
├── Pieces/
├── Moves/
├── MoveGeneration/
├── Position/
├── Notation/
└── Extensions/
```

#### 3. ChessOpeningTrainer.Domain

Contains the application's business entities and domain rules.

Responsibilities:
- Opening repertoires.
- Chess openings.
- Opening lines.
- Training sessions.
- Training progress.

#### 4. ChessOpeningTrainer.Application

Contains application workflows and coordinates interactions between the domain, chess core, and infrastructure.

Responsibilities:
- Opening management.
- Training session management.
- Repertoire management.
- Move validation workflows.
- Training progress tracking.
- Application service interfaces.

#### 5. ChessOpeningTrainer.Infrastructure

Implements external integrations and persistence.

Responsibilities:
- Stockfish integration.
- UCI communication.
- PostgreSQL connectivity.
- Entity Framework Core configuration.
- Repository implementations.
- Database migrations.

#### 6. ChessOpeningTrainer.Tests

Contains automated tests for the application.

Responsibilities:
- Bitboard tests.
- Move generation tests.
- Position validation tests.
- Make/unmake move tests.
- FEN and SAN tests.
- Application service tests.
- Integration tests.

## Chess Core and Stockfish

The application deliberately separates chess rules from engine analysis.

**Custom C# Chess Core**

Responsible for:
- Representing chess positions.
- Generating legal moves.
- Validating moves.
- Updating board states.
- Maintaining castling rights and en passant information.
- Supporting FEN and SAN notation.

**Stockfish**

Responsible for:
- Analyzing chess positions.
- Suggesting the best moves.
- Evaluating positions.
- Identifying inaccuracies and mistakes.
- Providing engine analysis for training.

Stockfish will be integrated through the Universal Chess Interface (UCI) protocol.

The application will not depend on Stockfish to implement its fundamental chess rules.

## Project Dependencies

The intended project dependency structure is:

```text
Web
├── Application
└── Infrastructure

Application
├── Core
└── Domain

Infrastructure
├── Application
└── Domain

Domain
└── Core
```

Tests reference the projects they need to verify.

The dependency structure keeps the presentation layer separate from the chess implementation and makes the core independently testable.

## Getting Started

### Prerequisites

- .NET SDK
- Git
- PostgreSQL (when database functionality is implemented)
- Stockfish (when engine integration is implemented)

### Clone the Repository

```bash
git clone <repository-url>
cd ChessOpeningTrainer
```

### Restore Dependencies

```bash
dotnet restore
```

### Build the Solution

```bash
dotnet build
```

### Run the Application

```bash
dotnet run --project ChessOpeningTrainer.Web
```

### Run Tests

```bash
dotnet test
```

## Development Roadmap

### Phase 1: Chess Core

- [ ] Implement square representation.
- [ ] Implement piece representation.
- [ ] Implement bitboard operations.
- [ ] Implement board representation.
- [ ] Implement position management.
- [ ] Implement move encoding.
- [ ] Implement pseudo-legal move generation.
- [ ] Implement legal move validation.
- [ ] Implement make/unmake move.
- [ ] Implement FEN parsing and serialization.
- [ ] Implement SAN notation.

### Phase 2: Interactive Chessboard

- [ ] Create chessboard component.
- [ ] Render chess pieces.
- [ ] Implement piece selection.
- [ ] Implement legal move highlighting.
- [ ] Implement move history.
- [ ] Implement board navigation.
- [ ] Implement promotion selection.
- [ ] Handle checkmate and stalemate.

### Phase 3: Opening Training

- [ ] Create opening entities.
- [ ] Create opening repertoires.
- [ ] Implement guided opening lessons.
- [ ] Add move explanations.
- [ ] Implement hints.
- [ ] Track training accuracy.

### Phase 4: Database and Authentication

- [ ] Configure PostgreSQL.
- [ ] Integrate Entity Framework Core.
- [ ] Implement database migrations.
- [ ] Configure ASP.NET Core Identity.
- [ ] Persist user repertoires.
- [ ] Persist training sessions.

### Phase 5: Stockfish Integration

- [ ] Configure Stockfish executable.
- [ ] Implement UCI communication.
- [ ] Implement engine process management.
- [ ] Request position evaluations.
- [ ] Retrieve best-move suggestions.
- [ ] Display engine analysis.

### Phase 6: Advanced Features

- [ ] PGN import and export.
- [ ] Spaced repetition.
- [ ] Opening statistics.
- [ ] Training dashboard.
- [ ] Move quality analysis.
- [ ] Docker deployment.
- [ ] CI/CD pipeline.

## Development Principles

The project follows these principles:

- **Separation of concerns:** Each project has a clearly defined responsibility.
- **Maintainability:** Keep classes focused and avoid unnecessary coupling.
- **Testability:** Chess logic should be independently testable.
- **Documentation:** Use XML documentation comments and meaningful code comments where they clarify implementation details.
- **Consistency:** Follow established C# naming conventions and coding practices.
- **Incremental development:** Implement and test individual components before integrating them.

---

**Chess Opening Trainer** — Learn openings, understand positions, and improve your chess.
