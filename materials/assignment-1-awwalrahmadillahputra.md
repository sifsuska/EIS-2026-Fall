# Assignment 1 - Summary of 2 Information System Terms
- Name: Awwal Rahmadillah Putra
- NIM: 12550314970
- GitHub: awwalrahmadillahputra

## 1. First Term: API (Application Programming Interface)
- **Definition:** An API is a set of rules and endpoints that lets two different software applications communicate and exchange data with each other without needing to know how the other system is built internally. One system sends a structured request, and the other returns a response—commonly formatted as JSON—only exposing the parts it chooses to share.
- **Real-Life Example:** Think of a waiter at a restaurant. You do not walk straight into the kitchen to cook your own meal or check how the stove works; you read the menu, tell the waiter what you want, and the waiter brings the dish back to your table. In a real information system, an online store uses a payment gateway API so customers can pay via bank transfer or e-wallet without the store storing sensitive banking credentials itself.
- **Why It Matters in Information Systems:** Modern information systems rarely run as one isolated app. APIs let separate modules—such as mobile apps, web dashboards, authentication services, and payment providers—share live data safely and reliably, so teams can update one component without rebuilding the whole system.

## 2. Second Term: Database Indexing
- **Definition:** A database index is a separate lookup structure created on one or more columns of a database table so the system can locate specific rows quickly instead of scanning the entire table from top to bottom. While it speeds up read queries, it takes extra storage space and slightly slows down inserts or updates because the index also has to be kept up to date.
- **Real-Life Example:** Imagine looking for the topic "Normalization" inside a 600-page textbook. Reading every single page from page 1 takes too long, so you flip to the alphabetical index at the back, find the exact page number, and jump straight there. In a university database holding tens of thousands of student records, indexing the `nim` column lets an academic portal pull up one student's profile in milliseconds rather than checking every row in the table.
- **Why It Matters in Information Systems:** As organizational data grows, poorly indexed tables are one of the most common reasons dashboards, reports, and search forms turn sluggish. Choosing the right indexes keeps response times fast for everyday users and reduces unnecessary load on the database server.

## Conclusion
APIs and database indexing handle two different sides of keeping an information system useful: APIs control how cleanly separate systems pass data between each other, while indexing controls how fast a system finds stored data once a request arrives. Understanding both in plain terms makes it much easier for technical teams and non-technical stakeholders to discuss performance, integration, and real-world system trade-offs.

## Sources
- Laudon, K. C., & Laudon, J. P. (2020). *Management Information Systems: Managing the Digital Firm*. Pearson.
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O'Reilly Media.
- EIS Course Materials — English for Information Systems, Fall Semester 2026