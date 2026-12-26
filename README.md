# 🧑‍💼 OrangeHRM – Web Automation Testing

Automated UI tests for the **Admin > Job** module of the [OrangeHRM demo site](https://opensource-demo.orangehrmlive.com/), built with **Selenium**, **Java**, **TestNG** and **Maven**, together with the full set of QA documentation.

Planned, designed and executed by **Mohammad Badawi**.

---

## 🧰 Tech Stack

| Area | Tools |
|------|-------|
| Language | Java 24 |
| Web automation | Selenium WebDriver 4.35 (Chrome) |
| Test runner | TestNG 7.11 |
| Build | Maven |

---

## 🧪 What Is Tested

| Suite | Feature | Examples |
|-------|---------|----------|
| TS1 | Job Titles | Add, edit, delete, empty title, duplicate, long and special-character titles |
| TS2 | Pay Grades | Add, edit, delete, currencies, minimum must be less than maximum |
| TS3 | Employment Status | Add, edit, delete, empty name, duplicates |
| TS4 | Job Categories | Add, edit, delete one or several, empty name, duplicates |
| TS5 | Work Shifts | Add, delete, "From" must be before "To", overlapping shifts, assign and remove employees |

---

## 📊 Results

| Executed | Passed | Failed |
|:---:|:---:|:---:|
| 33 | 31 | 2 |

From the [Test Summary Report](docs/06_Test_Summary_Report.xlsx). Defects are described in the [Bug Report](docs/04_Bug_Report.xlsx).

---

## 📂 Project Structure

```
├── docs/                       # SRS, Test Plan, Test Cases, Bug Report, RTM, Summary
├── src/
│   ├── main/java/BasePackage/
│   │   └── BaseTest.java       # Browser setup, login, teardown, shared helpers
│   └── test/java/OrangeHRM/
│       ├── TS1_JobTitles.java
│       ├── TS2_PayGrades.java
│       ├── TS3_EmploymentStatus.java
│       ├── TS4_JobCategories.java
│       └── TS5_WorkShifts.java
├── pom.xml
└── testng.xml                  # Runs the five suites in parallel
```

---

## ⚙️ How to Run

**Prerequisites:** JDK 24 or newer, Maven and Google Chrome.

```bash
git clone https://github.com/Mo-Badawi/OrangeHRM_Automation_Testing.git
cd OrangeHRM_Automation_Testing
mvn clean test -Dsurefire.suiteXmlFiles=testng.xml
```

The tests use the public OrangeHRM demo site. Its data is shared and changes often, so results can vary between runs.

---

## 🔗 More QA Work

See my full QA portfolio: **[Software-Quality-Assurance](https://github.com/Mo-Badawi/Software-Quality-Assurance)**
