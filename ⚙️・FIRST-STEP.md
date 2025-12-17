### 1. Project Overview & Objectives

* **Goal:** Implement the logic for the **Adventure Activity Recommender** system. This system suggests leisure activities based on weather conditions, user health status, and venue characteristics.


* **Build Tool:** Maven.
* **Methodology:** The implementation prioritizes correctness in logic handling (specifically overlapping conditions) and testability, adhering to the requirements for future coverage analysis (Step 2 and Step 3).

### 2. Architectural Design

Following the course guidelines, we have enforced a strict separation between the User Interface and the Business Logic.

#### 2.1. Domain Layer (Business Logic)

This layer encapsulates the decision-making rules for the adventure company.

* **Class:** `ActivityRecommender`
* **Core Method:** `getRecommendation(...)`
* **Return Type Strategy:** Unlike simpler problems, this logic requires returning a `List<String>` instead of a single String or Error Code. This design decision was made because certain conditions (e.g., Temperature > 30°C) allow for **multiple valid recommendations** simultaneously (e.g., "Go to the Beach" AND "Cultural Activities").


* **Validation:**
* **Health Check:** This is the primary "blocker". If the user is not healthy or has symptoms, the system immediately returns a rejection message, bypassing weather checks.


* **Parameter Checks:** The method accepts standardized inputs (temperature as `double`, humidity as `int`, others as `boolean`).



#### 2.2. User Interface Layer (CLI)

A command-line interface was designed to interact with the user.

* **Input Handling:** Specialized methods to read:
* Booleans (for health, precipitation, clouds, capacity).
* Doubles (for temperature).
* Integers (for humidity).


* **Output Handling:** The UI is responsible for iterating over the `List<String>` returned by the domain layer and printing each recommendation to the console. It handles the display of the "Stay at home" message as just another valid result.

### 3. Implementation Process: "How we got here"

The coding process was driven by the specific logical complexity of the problem statement:

* **Requirement Analysis:**
* We identified 8 distinct logical paths (Health Rejection, Stay Home, Skiing, Hiking, Spring Catalog, Cultural, Beach, Pool) .


* We identified that rules are **not mutually exclusive**. For example, a temperature of 33°C is valid for both "Cultural Activities" (Range 25-35) and "Beach" (>30).




* **Refactoring for Correctness (Avoiding `else-if` chains):**
* A critical implementation detail is the avoidance of `else-if` chains for the activity rules. Using `else-if` would have caused bugs where the system returns only the first match and ignores subsequent valid activities.
* Instead, we implemented a series of independent `if` statements that append to a result list. This ensures that the code behaves correctly for test cases involving overlapping conditions.




* **SOLID Principles:**
* **Single Responsibility Principle (SRP):** The `ActivityRecommender` class contains pure boolean logic and strictly returns data. It has no dependency on `System.out` or `Scanner`.



### 4. Technical Details & Conventions

* **Language:** Java.
* **Testing Preparation:** The code is structured to facilitate **MC/DC (Modified Condition/Decision Coverage)** testing. Complex conditions (e.g., the "Spring Catalog" rule involving temperature, rain, clouds, and humidity) are written in single compound boolean statements to allow for precise coverage analysis in the next steps.


* **Repository State:** The code is currently in the `develop` branch, ready for integration.

### 5. Next Steps (Handover)

This implementation is now handed over to **Pair 2**. They will be responsible for:

1. Defining the **Test Values** using Equivalence Partitioning and Boundary Value Analysis (focusing on temperature boundaries like 0, 15, 25, 30, 35).


2. Designing the **Test Cases** to achieve 100% Decision Coverage and MC/DC coverage, specifically verifying the overlapping logic we implemented.