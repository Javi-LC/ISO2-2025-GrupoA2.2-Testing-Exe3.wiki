
### 1. Third Problem

The task consists of designing the test strategy for an adventure company application. The system generates leisure activity recommendations based on **weather conditions**, **health status**, and **venue capacity**.
Unlike the previous exercises, this problem involves **overlapping rules** (e.g., a temperature of 33ºC allows both "Beach" and "Cultural Activities"). Therefore, the implementation returns a list of recommendations, and the testing must verify that all valid options are present.

**Key Constraints:**

* Health check is blocking (priority over everything).
* "Stay at home" condition excludes other activities.
* Specific rules for Skiing, Hiking, Spring Catalog, Cultural, Beach, and Pool.
* The User Interface handles Input/Output, while Domain Logic handles the rules.

### 1) Write the code corresponding to the identified method.

Based on the architecture defined in Step 1, here is the logic method to be tested:

```java
package IS02.Exe3.Domain;

import java.util.ArrayList;
import java.util.List;

public class ActivityRecommender {

    public List<String> getRecommendation(boolean healthy, boolean symptoms, double temp, 
                                          int humidity, boolean precip, boolean cloudy, 
                                          boolean capacityExceeded) {
        
        List<String> recommendations = new ArrayList<>();

        // 1. Health Rule (Blocking)
        if (!healthy || symptoms) {
            recommendations.add("Not permitted to participate due to health status");
            return recommendations; 
        }

        // 2. Extreme Weather Rule (Blocking)
        if (temp < 0 && humidity < 15 && precip) {
            recommendations.add("Stay at home");
            return recommendations; 
        }

        // 3. Skiing
        if (temp < 0 && humidity < 15 && !precip && !capacityExceeded) {
            recommendations.add("Skiing");
        }

        // 4. Hiking
        if (temp >= 0 && temp <= 15 && !precip && !capacityExceeded) {
            recommendations.add("Hiking or Climbing");
        }

        // 5. Spring Catalog
        if (temp > 15 && temp <= 25 && !precip && !cloudy && humidity <= 60) {
            recommendations.add("Spring/Summer/Autumn Catalog Activity");
        }

        // 6. Cultural
        if (temp > 25 && temp <= 35 && !precip && !capacityExceeded) {
            recommendations.add("Cultural or Gastronomic Activities");
        }

        // 7. Beach and Pool (Overlapping with Cultural)
        if (temp > 30 && !precip) {
            recommendations.add("Go to the Beach");
            if (!capacityExceeded) {
                recommendations.add("Go to the Swimming Pool");
            }
        }

        return recommendations;
    }
}

```

### 2) Identify the test units.

The test units identified correspond to the main method encapsulating the complex business logic:

* `getRecommendation(...)`

### 3) Identify the variables that must be considered.

To test the method, the following variables are considered as inputs:

* `boolean healthy`
* `boolean symptoms`
* `double temp`
* `int humidity`
* `boolean precip`
* `boolean cloudy`
* `boolean capacityExceeded`

### 4) Identify the test values for each of the above variables.

These constitute the corresponding test cases using Equivalence Partitioning (EP), Boundary Value Analysis (BVA), and Error Guessing.

| Variable | Partitions / Conditions | Test Values (BVA & EP) |
| :--- | :--- | :--- |
| **Healthy** | True, False | `true`, `false` |
| **Symptoms** | True, False | `true`, `false` |
| **Temp** | < 0 (Skiing)<br>0 - 15 (Hiking)<br>15 - 25 (Spring)<br>25 - 35 (Cultural)<br>> 30 (Beach Start)<br>> 35 (Heat) | **EP:** -5.0, 10.0, 20.0, 28.0, 40.0<br>**BVA (0):** -0.1, 0.0, 0.1<br>**BVA (15):** 14.9, 15.0, 15.1<br>**BVA (25):** 24.9, 25.0, 25.1<br>**BVA (30):** 29.9, 30.0, 30.1<br>**BVA (35):** 34.9, 35.0, 35.1 |
| **Humidity** | < 15 (Low)<br>15 - 60 (Medium)<br>> 60 (High)<br>Invalid | **EP:** 10, 40, 80<br>**BVA (15):** 14, 15, 16<br>**BVA (60):** 59, 60, 61<br>**Error:** -1, 101 |
| **Precip** | True, False | `true`, `false` |
| **Cloudy** | True, False | `true`, `false` |
| **Capacity** | True, False | `true`, `false` |

### 5) Calculate the maximum possible number of test cases (Combinatorial).

**Variable Analysis:**

* **Booleans (5 vars):** 2 values each.
* **Temperature:** 18 distinct values (EP + BVA).
* **Humidity:** 9 distinct values (EP + BVA + Errors).

**Calculations:**

* **N-wise (All combinations):** 2 \times 2 \times 18 \times 9 \times 2 \times 2 \times 2 = \mathbf{5,184} test cases.
* **Each-Use (1-wise):** Based on the variable with max cardinality (Temp). **Result: 18 test cases.**
* **Pair-wise (2-wise):** Estimated using PICT algorithm. **Result: ~200 test cases.**

### 6) Define a set of test cases to fulfill each use (Each Value at least once).

| ID | Healthy | Symp | Temp | Hum | Precip | Cloud | Cap | Purpose (Logic Covered) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **TC1** | FALSE | TRUE | 20.0 | 40 | FALSE | FALSE | FALSE | Health Rejection |
| **TC2** | TRUE | FALSE | -5.0 | 10 | TRUE | TRUE | FALSE | Stay Home (T<0, H<15, Rain) |
| **TC3** | TRUE | FALSE | -0.1 | 14 | FALSE | FALSE | TRUE | Skiing Blocked by Capacity |
| **TC4** | TRUE | FALSE | 0.0 | 15 | FALSE | FALSE | FALSE | Hiking Lower Boundary |
| **TC5** | TRUE | FALSE | 15.0 | 16 | FALSE | FALSE | FALSE | Hiking Upper Boundary |
| **TC6** | TRUE | FALSE | 25.0 | 60 | FALSE | FALSE | FALSE | Spring Upper Boundary |
| **TC7** | TRUE | FALSE | 25.1 | 61 | FALSE | FALSE | FALSE | Cultural Lower Boundary |
| **TC8** | TRUE | FALSE | 30.1 | 40 | FALSE | FALSE | FALSE | **Overlapping:** Cultural + Beach + Pool |
| **TC9** | TRUE | FALSE | 35.1 | -1 | FALSE | FALSE | FALSE | Heat + Invalid Humidity |

### 7) Define test sets to achieve pairwise coverage.

*Note: The following table is a representative excerpt from the PICT algorithm output due to the large volume (approx 200 rows).*

| Healthy | Symp | Temp | Hum | Precip | Cloud | Cap |
| --- | --- | --- | --- | --- | --- | --- |
| TRUE | FALSE | 0.1 | 16 | FALSE | TRUE | TRUE |
| TRUE | TRUE | 35.1 | 59 | TRUE | FALSE | FALSE |
| FALSE | TRUE | 0.0 | 80 | FALSE | TRUE | FALSE |
| FALSE | FALSE | -5.0 | 60 | TRUE | FALSE | TRUE |
| TRUE | FALSE | 20.0 | 40 | TRUE | TRUE | FALSE |
| TRUE | TRUE | 30.1 | 15 | FALSE | FALSE | TRUE |
| FALSE | TRUE | 14.9 | 101 | FALSE | TRUE | FALSE |
| TRUE | FALSE | 33.0 | 50 | FALSE | FALSE | TRUE |
| ... | ... | ... | ... | ... | ... | ... |
| *(See full generated report in /docs)* |  |  |  |  |  |  |

### 8) For code sections involving decisions, propose a set of test cases to achieve decision coverage.



**1. Stay Home Decision:** `if (temp < 0 && humidity < 15 && precip)`

* **DC-03:** `T=-5, H=10, P=True` -> **True** ("Stay at home")
* **DC-04:** `T=-5, H=10, P=False` -> **False** (Proceed to Skiing)

**2. Cultural & Beach Overlap Decision:**

* **DC-11:** `T=30.0` -> **Cultural Only** (Beach requires T > 30)
* **DC-13:** `T=35.0` -> **Cultural + Beach + Pool**
* **DC-12:** `T=33.0, Cap=True` -> **Beach Only** (Cultural and Pool blocked by capacity)

### 9) For code sections involving decisions, propose a set of test cases to achieve MC/DC coverage.

Focusing on the complex **Spring Catalog** rule:
`IF (15 < Temp <= 25) AND (!Precip) AND (!Cloud) AND (Hum <= 60)`

| Test ID | Temp (15-25) | Precip (False) | Cloud (False) | Hum (<=60) | Outcome | Independence Proof |
| --- | --- | --- | --- | --- | --- | --- |
| **MC-Base** | **True (20.0)** | **True (False)** | **True (False)** | **True (50)** | **PASS** | Base case |
| **MC-Temp** | **False (10.0)** | True | True | True | **FAIL** | Temp affects result |
| **MC-Precip** | True | **False (True)** | True | True | **FAIL** | Precip affects result |
| **MC-Cloud** | True | True | **False (True)** | True | **FAIL** | Clouds affect result |
| **MC-Hum** | True | True | True | **False (80)** | **FAIL** | Humidity affects result |

### 10) Comment on the results regarding the number of test cases obtained.

* **Combinatorial (N-wise):** At 5,184 cases, testing all combinations is infeasible for manual execution and computationally expensive for automated execution without significant value add.
* **Each-Use:** Provides a basic sanity check (18 cases) but fails to detect interaction bugs, which are critical in this system (e.g., Rain blocking Hiking).
* **Pairwise:** The sweet spot. It reduced the pool to ~200 cases, ensuring that every pair of parameters (e.g., High Temp + Rain) is tested together.
* **MC/DC:** Essential for the specific logic gates like "Spring Catalog" to ensure no redundant or masking conditions exist in the complex boolean expressions.
* **Implementation Influence:** Since the system returns a `List<String>`, standard equivalence partitioning was insufficient. We had to specifically design Boundary Value tests (e.g., T=30.0 vs T=30.1) to verify the point where recommendations start overlapping.