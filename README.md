# ⚙️ SmartRoutines | Advanced Event-Driven Automation Engine

SmartRoutines is a robust, high-performance background automation service for Windows, developed using **C# and .NET**. Inspired by sophisticated task schedulers, it empowers users to define complex, automated workflows (Routines) that execute specific Actions based on environmental and systemic Triggers.

This project was built from the ground up focusing on **Clean Architecture**, **Multithreading**, and **Design Patterns** to ensure a highly scalable and maintainable codebase.

## 🚀 Key Features
- **Event-Driven Execution:** Monitors system states (e.g., Battery level, Wi-Fi connection, System Idle, Time) and automatically triggers predefined actions.
- **Precision Background Engine:** A highly optimized, thread-safe heartbeat loop running on background threads ensures sub-second trigger evaluation without blocking the UI.
- **Concurrent Workflows:** Executes multiple routines simultaneously using `Task.Run` fire-and-forget execution, while respecting a strict `MaxConcurrencyLimit`.
- **Soft Deletion & Audit Logging:** Tracks execution history comprehensively. Employs EF Core Global Query Filters to support soft deletion for routines and action entries.

## 🏗️ Architectural Excellence

The solution follows a strict **N-Tier (Clean Architecture)** design to cleanly separate concerns:

- **`SmartRoutines.Core`**: The heart of the application. Contains Domain Entities, Interfaces (`IAutomationEngine`, `IAction`, `ITrigger`), Custom Exceptions, and Events. *Zero dependencies on infrastructure.*
- **`SmartRoutines.Data`**: The persistence layer. Implements **Entity Framework Core**, the **Repository Pattern**, and the **Unit of Work Pattern** for safe transactional database operations.
- **`SmartRoutines.Logic`**: The brain of the system. Contains the `AutomationEngine`, `TriggerMonitors`, and `ActionExecutors`.
- **`SmartRoutines.UI`**: The presentation layer (WinForms) handling user interactions and Dependency Injection bootstrapping.

## 🧠 Advanced Engineering & Patterns

This project is a showcase of advanced software engineering principles:

- **Flawless Dependency Injection (DI):** Intelligently avoids "Captive Dependency" memory leaks by utilizing `IServiceScopeFactory` to resolve transient/scoped Database contexts dynamically within a Singleton engine.
- **Task Management & Cancellation:** Implements `CancellationTokenSource` linking to gracefully manage, interrupt, or stop concurrent background tasks without leaving orphaned threads.
- **Design Patterns in Action:** 
  - **Strategy Pattern:** Isolates Action and Trigger execution logic, making the system highly extensible.
  - **Factory Pattern:** Dynamically instantiates the correct Trigger or Action based on database configurations (`TriggerFactory`).
  - **Observer Pattern:** Dispatches real-time events (`RoutineStarted`, `LogEmitted`) to keep the UI fully synced with the background engine.
- **Thread Safety:** Extensively utilizes `ConcurrentDictionary` to safely cache triggers and manage running cancellation tokens across multiple threads.

## 📂 File Structure

```text
SmartRoutines/
|-- SmartRoutines.Core/         # Interfaces, Domain Models, Events, Exceptions
|-- SmartRoutines.Data/         # EF Core DbContext, Repositories, UnitOfWork, Migrations
|-- SmartRoutines.Logic/        # AutomationEngine, ActionExecutors, TriggerMonitors
|-- SmartRoutines.UI/           # WinForms UI, DI Configuration, AppSettings
`-- Test/                       # Integration testing harness
```

## 🛠️ Getting Started

1. Clone the repository.
2. Ensure you have the .NET 8 SDK installed.
3. The database connection string is located in `SmartRoutines.UI/appsettings.json`. Update `DefaultConnection` if necessary.
4. Run `Update-Database` from the Package Manager Console (targeting the Data project) to apply EF Core migrations.
5. Set `SmartRoutines.UI` as the Startup Project and run.
