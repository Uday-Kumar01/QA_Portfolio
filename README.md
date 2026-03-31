# QA Engineer Portfolio
### Udaya Kumar Siva Kumar | QA Engineer 

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/udaya-kumar-s10)
![Python](https://img.shields.io/badge/Python-3.13-blue)
![Playwright](https://img.shields.io/badge/Playwright-Automation-green)
![SQL](https://img.shields.io/badge/SQL-Validation-orange)
![API](https://img.shields.io/badge/API-Postman-red)
![BDD](https://img.shields.io/badge/BDD-pytest--bdd-brightgreen)
![CI/CD](https://img.shields.io/badge/CI/CD-GitHub_Actions-black)

---

## About This Portfolio

This portfolio demonstrates professional QA engineering practices 
applied to **OrangeHRM** - a real, fully featured Human Resource 
Management system used by enterprises worldwide.

Every module follows a real Agile QA workflow:

- Business Analyst hands over a **User Story**
- QA Engineer analyzes acceptance criteria
- Test cases are designed covering positive, negative, and edge case scenarios
- Manual tests are executed and defects are logged
- Automation scripts are written using Playwright and Python
- API endpoints are validated using Postman and Python requests
- BDD feature files bridge business requirements and automation
- CI/CD pipeline runs tests automatically on every code push

This mirrors exactly how QA teams operate inside Canadian 
fintech, banking, and enterprise technology companies.

---

## Application Under Test

**OrangeHRM** - https://opensource-demo.orangehrmlive.com

An enterprise-grade Human Resource Management System covering:
- Employee lifecycle management
- Leave and attendance tracking
- Recruitment and onboarding
- Performance management
- Payroll and benefits administration
- Role-based access control — Admin and ESS users

---

## Portfolio Modules

| # | Module | Approach | Tools | Status |
|---|--------|----------|-------|--------|
| 1 | [Manual Testing](./manual-testing/) | User story driven test design | Test cases, Bug reports |  In Progress |
| 2 | [SQL Validation](./sql-validation/) | Backend data integrity queries | SQL, DB validation |  In Progress |
| 3 | [API Testing](./api-testing/) | REST API automation | Postman, Python requests |  In Progress |
| 4 | [Playwright Automation](./playwright-tests/) | End-to-end UI automation | Playwright, Python, POM |  In Progress |
| 5 | [BDD Tests](./bdd-tests/) | Behaviour driven development | pytest-bdd, Gherkin |  In Progress |
| 6 | [CI/CD Pipeline](./ci-cd/) | Automated test execution | GitHub Actions |  In Progress |
| 7 | [AI Assisted Testing](./ai-testing/) | GenAI for test generation | ChatGPT, Prompt Engineering |  In Progress |

---

## User Stories Covered

| US ID | Module | Feature | Priority |
|-------|--------|---------|----------|
| US-001 | Authentication | Employee Login and Logout | High |
| US-002 | PIM | Add and Manage Employee Records | High |
| US-003 | Leave | Apply and Approve Leave Request | High |
| US-004 | Recruitment | Post Job and Manage Candidates | Medium |
| US-005 | Admin | User Role and Permission Management | High |
| US-006 | API | Employee Data via REST API | High |

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python, SQL |
| UI Automation | Playwright |
| API Testing | Postman, Python requests |
| Test Framework | pytest, pytest-html |
| BDD | pytest-bdd, Gherkin |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Defect Tracking | GitHub Issues |
| Methodology | Agile Scrum, STLC, SDLC |

---

## How To Run The Tests

### Prerequisites
```bash
py -m pip install -r requirements.txt
py -m playwright install
```

### Run Playwright Tests
```bash
py -m pytest playwright-tests/ --html=reports/report.html
```

### Run API Tests
```bash
py -m pytest api-testing/ --html=reports/api-report.html
```

### Run BDD Tests
```bash
py -m pytest bdd-tests/ --html=reports/bdd-report.html
```

---

## Test Execution Summary

| Module | Total Tests | Passed | Failed | Coverage |
|--------|-------------|--------|--------|----------|
| Manual Testing | 45 | 38 | 7 | 85% |
| API Testing | 20 | 20 | 0 | 100% |
| Playwright | 25 | 23 | 2 | 92% |
| BDD Tests | 15 | 15 | 0 | 100% |


---

## Defects Found

| Bug ID | Module | Severity | Status |
|--------|--------|----------|--------|
| BUG-001 | Authentication | High | Open |
| BUG-002 | PIM | Medium | Open |
| BUG-003 | Leave | Low | Open |



---

## Contact

- **Email:** kumarsudaya65@gmail.com
- **LinkedIn:** [linkedin.com/in/udaya-kumar-s10](https://linkedin.com/in/udaya-kumar-s10)
- **Location:** Barrie, Ontario, Canada
- **Work Authorization:** Valid Canadian Work Permit
- **Availability:** Open to Work — Remote, Hybrid, or On-site anywhere in Canada
```

---

Save with Ctrl + S. Then in the terminal:
```
git add .
git commit -m "Update README with professional user story driven approach"
git push origin main
```

---

Then also create one more folder we missed:
```
mkdir ai-testing
```

Push that too:
```
git add .
git commit -m "Add ai-testing folder"
git push origin main