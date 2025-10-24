# Discussion Journal

## Week 1 - 10/24/2025

### Topic 1: Database selection

- Context: we need a centralized database to store customer data that can be accessed by multiple different devices.

- Potential solution 1: Use the Computer Science department server to host a centralized database.

    - Pros: 0 cost; Dr. Preston Carman has stated that the University would host the database for free.

    - Cons: No guaranteed uptime; server maintenance or outages will prevent app functionality with unknown timelines due to the lack of a dedicated service team.

    - Decision: Will not host database at the University.

- Potential solution 2: AWS S3 Buckets

    - Pros: Well renowned for reliability; very well documented.

    - Cons: Very expensive; no free plan

    - Decision: Will not use AWS

- Potential Solution 3: Google Firebase

    - Pros: Spark plan supports 50k reads, 20k writes, and 20k deletes every day.

    - Cons: Little flexibility in terms of database systems, as we must use Firebase's NoSQL system to use the free version.

    - Decision: We will use Google Firebase's Spark plan to store and access customer records.

### Topic 2: Database Driver

- We need a way to manage the database.

    - Potential Solution 1: Use an SQL-based database management system such as MySQL or PostgreSQL.

    - Pros: Highly scalable, reliable, and effective for advanced querying.

    - Cons: Incompatible with Firebase's free NoSQL database management system; requires a rigid scheme (slower development).

    - Decision: We will stick with Firebase instead of using an SQL system. This application has <400 records, won't scale much more, and does not need advanced queries.

### Topic 3: Frontend Framework

- We need a user interface for employees and managers to access and use the application.

- Potential Solution 1: Flutter and Dart

    - Pros: Flutter is a clean and well documented UI framework with a rich set of pre-made components. Supports a build once, use everywhere feature where a single codebase can create applications for 6 different platforms (including web and iOS). 

    - Cons: Limited 3rd party libraries. A higher learning curve since 4 team members have never used Dart or Flutter before. 

    - Decision: We will not be using Dart and Flutter

Potential Solution 2: React.js and JavaScript

    - Pros: Team is more experienced with React and JS. Very large set of 3rd party libraries.

    - Cons: Not a framework, but a library, requiring additional external tools and libraries that may complicate development. Only supports 1 platform (web). 

    - Decision: We will use React.js and JavaScript to build our frontend UI.
