### 1. Summary

* **Responsible Team:** Pair 2 (Testing & QA)
* **Objective:** Implement the test cases designed in Step 2 using **JUnit 5** to validate the `ActivityRecommender` logic. A key goal was to verify **MC/DC coverage** due to the complex boolean expressions in the business rules.
* **Target Coverage:** > 80% (Achieved: **100%** on logic branches).

### 2. Implementation Strategy

The implementation was carried out in the `feature/testing-activity-recommender` branch, ensuring isolation before merging into `develop`.

#### 2.1. Tools & Frameworks

* 
**JUnit 5 (Jupiter):** Essential for its `@ParameterizedTest` and `@CsvSource` capabilities, which allowed us to efficiently test the combinatorial explosion of weather conditions .


* **Maven Surefire Plugin:** For test execution lifecycle management.
* **JaCoCo (Java Code Coverage):** For generating the coverage reports to prove we hit every condition.

#### 2.2. Mapping Theory to Code

We strictly followed the test design document (Step 2) to ensure full traceability:

* 
**Equivalence Partitioning & Error Guessing:** Implemented via standard `@Test` methods for distinct behaviors like `testHealthRejection` and `testStayHomeConditions`.


* **Boundary Value Analysis (BVA):** We used parameterized tests to hit the exact edges of the temperature ranges (e.g., 15.0 vs 15.1 for Hiking/Spring transition) and humidity limits.
* **Overlapping Logic Validation:** Unlike standard tests, we implemented assertions using `assertTrue(result.contains(...))` and list size checks. This verified that for inputs like `Temp=33ºC`, the system correctly returns **both** "Cultural Activities" and "Go to the Beach" .


* 
**MC/DC Coverage:** Specifically for the "Spring Catalog" rule (which depends on Temp, Rain, Clouds, and Humidity), we implemented the independent condition tests defined in Step 2 to ensure no condition masked another.



### 3. Test Execution Results

The tests were executed using the Maven lifecycle (`mvn test`). All defined test cases passed successfully, validating the robustness of the Domain Layer implemented in Step 1.

> 
<img width="783" height="136" alt="image" src="https://github.com/user-attachments/assets/bf17b9cf-fade-4fe0-9a58-b344080529ae" />

> *Caption: Figure 1. Successful execution of JUnit 5 test suite in IDE showing green bars for all parameterized cases.*

### 4. Code Coverage Analysis (JaCoCo)

According to the requirements, a minimum of 80% coverage is mandatory. Our implementation achieved excellent metrics, ensuring that all overlapping critical paths were traversed.

#### 4.1. Global Coverage Report

The following report shows the overall metrics for the project packages.

> <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/302751a9-7acc-4ffc-b5bc-17a8fe4adf82" />

> *Caption: Figure 2. JaCoCo Global Coverage Report showing high instruction coverage.*

#### 4.2. Class-Level Analysis (ActivityRecommender)

Detailed analysis of the `ActivityRecommender` class confirms that:

* **Green Lines (Full Coverage):** All `if` statements, including the complex compound boolean for the Spring Catalog, are fully covered.
* **No Missed Branches:** The MC/DC strategy ensured that we entered both the `true` and `false` paths for every single condition (Temp, Precip, Cloud, Hum, Cap).

> <img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/0b924e24-1682-4aa4-a6c6-ea1f06541150" />
> *Caption: Figure 3. Source code visualization indicating fully covered branches (green diamonds) in the getRecommendation method.*

### 5. Conclusions

1. **Complexity Handled:** The implementation of test cases successfully validates the overlapping requirements (returning a List instead of a single value).
2. **MC/DC Achieved:** The use of specific parameterized tests allowed us to achieve Modified Condition/Decision Coverage on the Spring Catalog rule, proving that each weather variable independently affects the outcome.
3. **Quality:** The final product exceeds the quality standards required for this laboratory exercise, with no "dead code" or unreachable branches detected by JaCoCo.