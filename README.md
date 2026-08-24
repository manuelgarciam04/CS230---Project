Portfolio Reflection: The Gaming Room Design Document

Client Summary & Software Requirements
The client, The Gaming Room, was an existing game development company seeking to expand its popular single-player game, Draw It or Lose It, into a multi-platform, multiplayer application. They needed a software design that would allow the game to run seamlessly on a web browser, a mobile app, and a dedicated gaming console while serving multiple concurrent game instances and players. To achieve this, the architecture required a centralized server-side data structure that prevented duplicate entity creation (such as game titles, teams, and active player sessions) using a unified memory-management service layer.

Key Strengths in Documentation
What I did particularly well was detailing the architectural pattern choices and explicitly mapping requirements to software design patterns. Specifically, clearly documenting the implementation of the Singleton Pattern for the GameService engine and the Iterator Pattern for entity retrieval provided a crisp, readable bridge between system architecture and actual code implementation. Additionally, incorporating UML class diagrams helped clearly illustrate entity relationships and component responsibilities for both client-side and team developers.

Impact of the Design Process on Coding
Working through the software design document prior to diving into code provided a clear structural blueprint that eliminated ambiguity during implementation. By resolving design decisions—such as restricting instance creation via private constructors and using synchronized memory access—at the document level, writing the actual Java backend code became significantly faster and less prone to logic errors or redundant refactoring.

Areas for Revision & Improvement
If I were to revise one part of the document, I would expand the REST API and Authentication Security section. While the initial design outlined the functional communication between client platforms and the server, I would improve it by providing explicit JSON request/response schema specifications, detailed HTTP status codes, and a more robust Token-Based Authentication (JWT) workflow to further simplify integration for frontend developers across web and mobile platforms.

Interpreting User & Client Needs
I interpreted client and user needs by translating high-level business goals (cross-platform play, dynamic session management, data consistency) into actionable technical constraints (thread-safe Singleton services, abstract entity models, and platform-agnostic REST endpoints). Considering the user’s needs is critical because technical elegance is meaningless if the end product fails to deliver a smooth, reliable experience. In multiplayer games, latency, inconsistent game state, or broken session joins immediately degrade user retention.

Approach to Software Design & Future Strategies
My approach focused on breaking down complex client requests into core structural domain entities (Games, Teams, Players) before defining how those components communicate. In the future, I will continue using a top-down approach: beginning with formal requirements analysis and UML visual modeling, followed by design pattern evaluation to ensure scalability and maintainability before writing code. Additionally, incorporating test-driven design (TDD) principles into early design artifacts will help ensure long-term code quality and testability.
