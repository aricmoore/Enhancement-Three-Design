# Enhancement Three: Databases

## **Introduction:**

The artifact selected for Enhancement One is `DBHelper.java` from my Inventory Application developed in CS 360: Mobile Architecture and Programming. The app as a whole acts as an inventory management solution that allows users to create, update, and track item quantities, and optionally receive SMS alerts for when items are out-of-stock. This class extends `SQLiteOpenHelper` and manages all database interactions, including creating tables, user authentication, SMS permissions, and full CRUD operations for inventory items. 

Originally, the database operations were functional but lacked advanced relational integrity features, optimized queries, and transactional safeguards. This enhancement introduced foreign key constraints with cascading deletes, transactional management for multi-step operations, search and filtering methods, and optional indexing on frequently queried fields to improve scalability and maintainability. 

This artifact was selected because it demonstrates my ability to design, manage, and optimize a relational database within a practical mobile application.

## **Original Artifact:**

[Visit the Original Artifact (four files)](https://github.com/aricmoore/Enhancement-Three-Design/tree/main/Original)

<details>
  <summary><strong>Enhancement Goal</strong></summary>

The objective of this enhancement was to strengthen  `DBHelper.java` by enforcing relational integrity, introducing transactional safeguards, and optimizing queries to ensure correctness, consistency, and overall maintainability of the database layer.

</details>

## **Enhanced Artifact:**

[Visit the Enhanced Artifact (five files)](https://github.com/aricmoore/Enhancement-Three-Design/tree/main/Enhanced)

<details>
  <summary><strong>Design and Implementation</strong></summary>

By enforcing foreign key constraints and cascading deletes, I was able to display an understanding of relational integrity and data consistency. The addition of transactional management highlights the importance of atomic operations for multi-step database interactions, while the new search and filtering methods illustrate practical SQL query design and efficiency. 

To support these changes, `InventoryItem.java` was lightly refactored to serve as a consistent domain model for database results, reinforcing object-oriented data handling across the application. Likewise, `ItemAdapter.java` was updated to consume database results through structured collections rather than raw arrays, ensuring seamless integration with the enhanced database layer. 

To ensure that this refactor remained compatible with the project as a whole, this enhancement was paired with a `DBHelperTest.java` file in order to validate all CRUD operations, search and filter functionality, and transaction logic (in which all tests passed successfully). 

Finally, consistent with the previous adapter enhancement, the original `String[][]` data representations were replaced with `List<InventoryItem> objects`, thereby normalizing the handling of data throughout the project and ensuring type safety and compatibility with the rest of the application.

Additionally, I applied best practices for database interactions by using parameterized queries to prevent SQL injection, centralizing connection management to reduce overhead, and implementing efficient cursor handling to minimize memory usage on the mobile device. Indexing frequently queried fields and structuring transactions carefully also ensures that the database performs well under scale and avoids data corruption in concurrent operations.

</details>

<details>
  <summary><strong>Reflections / Lessons Learned</strong></summary>

The process of enhancing this artifact was quite instructive for me. For instance, implementing foreign key constraints and cascading deletes required careful planning to avoid unintentional data loss, while the transactional logic helped reinforce the importance of wrapping multi-step operations to maintain database integrity. Introducing search and filtering operations buttressed the need for efficient query writing and the careful consideration of indexing for performance (facets that I hadn’t had the chance to apply practically at this stage in my career). 

A challenge I faced was integrating these enhancements without breaking existing UI interactions or adapter logic, especially given the shift from `String[][]` to `List<InventoryItem>`. Writing comprehensive unit tests in `DBHelperTest.java` helped verify each change incrementally, which emphasized how crucial testing is for both correctness and maintainability.

This enhancement allowed me apply theoretical database knowledge toward a practical application while still underpinning the importance of broader software engineering principles across modularity, scalability, and data integrity.

</details>

<details>
  <summary><strong>Course Outcomes</strong></summary>

This enhancement aligns with several course outcomes:
- **Outcome 2**: Clear inline documentation in `DBHelper.java`, `InventoryItem.java`, and the test suite demonstrates professional-quality communication of technical decisions and implementation details.
- **Outcome 3**: Implementing foreign key constraints, cascading deletes, indexing, and search/filter operations shows application of algorithmic principles and database design trade-offs to solve practical problems efficiently.
- **Outcome 4**: Use of parameterized queries, efficient cursor management, and transaction handling illustrates well-founded techniques for building reliable, high-performance mobile database solutions.
- **Outcome 5**: Applying input validation, parameterized queries, and transactional safeguards fosters a security mindset, mitigating risks such as SQL injection and data inconsistency.

</details>

- ---

<i>Thanks for stopping by! Check out my two other enhancements below:</i>
- [Enhancement One](https://github.com/aricmoore/Enhancement-One-Design)
- [Enhancement Two](https://github.com/aricmoore/Enhancement-Two-Design)

<sub>© 2026 Arielle Moore. All rights reserved. | CS 360: Mobile Architecture and Programming – Inventory Application | View my [portfolio](https://aricmoore.github.io/) for more projects.</sub>
