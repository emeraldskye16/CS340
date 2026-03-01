# CS340
Portfolio Reflection

Building Maintainable, Readable, and Adaptable Programs  
I prioritize maintainability by separating concerns and standardizing patterns, ensuring each part of the system has a clear job. In this project, I centralized all database operations in a dedicated CRUD class instead of distributing raw queries across UI callbacks. This approach provided several advantages:
1.	Single Source of Truth: All MongoDB interactions and error handling are in one module, simplifying updates to credentials or queries.
2.	Cleaner UI Code: Dash callbacks can focus on presentation logic, reducing complexity and allowing for easier safety checks.
3.	Adaptability: Adding features like filters required only new query dictionaries without refactoring the data layer.
The CRUD module is portable, allowing reuse for additional dashboards or microservices, and it seamlessly integrates into batch analytics.

Readability Practices  
•	Clear method contracts and consistent naming across CRUD methods.

•	Defensive checks in the UI layer to maintain usability.

•	Comprehensive project documentation for smooth onboarding.

My Problem-Solving Approach  
Starting with the client’s goal of efficiently identifying potential search-and-rescue dogs, I divided the project into three layers:
1.	Data Layer Design: Load datasets into MongoDB, create indexes, and set user roles for security.
2.	Domain Queries and Safety: Use query dictionaries for UI filters and add input validation.
3.	Interactive Visualization: Build a responsive Dash layout with tests for each callback to ensure a fluid user experience.

Differences from Prior Coursework  
Previously, assignments focused on single dimensions (e.g., algorithm correctness, static UIs). This project required a holistic approach that balanced user experience and maintainability.
Techniques for Future Databases  
•	Start with use-case indices and adjust as necessary.

•	Encapsulate data access behind a well-documented API.

•	Design UI as a consumer of query results to simplify data store changes.

•	Incorporate defensive UX from the beginning.

Importance of Computer Science  
Computer scientists convert real-world needs into reliable systems, as demonstrated in this project for Grazioso Salvare. The benefits include:

•	Operational Efficiency: Rapid filtering helps staff make quick decisions.

•	Decision Quality: Centralized data reduces errors in candidate selection.

•	Scalability: A modular CRUD layer facilitates future expansions.
