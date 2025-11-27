# Justification
The Jeopardy game was designed with modularity, extensibility, and maintainability in mind. A Template Method pattern drives the file-loading subsystem, ensuring consistent reading, parsing, and construction of questions across multiple formats (CSV, JSON, XML) while supporting the Open/Closed Principle for easy addition of new formats.

Core gameplay is coordinated through structured classes: the Board manages categories and questions, Question objects store content and points, and Player objects track names and scores. The TurnManager orchestrates gameplay, handling turn progression, active player selection, input processing, scoring, and detailed turn summaries.

User interactions are implemented via the Command Pattern, with commands like SelectCategoryCommand, SelectQuestionCommand, and AnswerCommand encapsulating player actions. This decouples input handling from the game engine, enabling modularity, testability, and automated end-to-end simulations using tools like JUnit.

The Observer Pattern supports leaderboard updates and reporting. The Leaderboard acts as the subject, notifying observers such as the Report class to generate turn-by-turn summaries and export reports in TXT, DOCX, or PDF formats using a Template Method-based reporting system. An EventLog subsystem captures every turn in a timestamped CSV log, ensuring a complete audit trail of gameplay actions.

This architecture emphasizes design patterns, clean separation of concerns, and flexibility, resulting in a robust, maintainable, and testable multiplayer Jeopardy application.

***
# SOLID Principles Application

The project intentionally applies the SOLID principles to ensure clean architecture, extensibility, and long-term maintainability.

* Single Responsibility Principle (SRP): Each major component was designed with a clearly defined role. Score manages point calculations, TurnManager coordinates turn sequencing, QuestionLoader exclusively handles file parsing, and EventLog is responsible solely for CSV audit logging. This separation allows each class to be tested and maintained independently.

* Open/Closed Principle (OCP): Core systems—such as the file loaders, command system, and reporting subsystem—are open to extension but closed to modification. New question formats, new command types, new report exporters, or additional gameplay features can be added by implementing new subclasses without altering existing logic.

* Liskov Substitution Principle (LSP): All loaders, commands, and observers follow common abstract types, allowing any subclass (e.g., CsvQuestionLoader, JsonQuestionLoader, or XmlQuestionLoader) to be used interchangeably without breaking client code. This ensures uniform behavior across all implementations.

* Interface Segregation Principle (ISP): Interfaces such as Command, Subject, and Observer are purpose-built and minimal, exposing only the operations their clients depend on. This prevents classes from being forced to implement unused methods and keeps dependencies clean.

* Dependency Inversion Principle (DIP): High-level modules rely on abstractions rather than concrete implementations. The PlayerConsole depends on the Command interface, the reporting system depends on the abstract ReportLoader, and the game engine interacts with the Subject/Observer interfaces. This approach improves flexibility, supports dependency injection, and greatly enhances unit testability through mock or stub objects.
