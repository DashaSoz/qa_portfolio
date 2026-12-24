# Test Summary Report — SauceDemo

## 1. Project Information

**Application:** SauceDemo  
**URL:** https://www.saucedemo.com  
**Testing Type:** Manual Functional Testing  
**Browser:** Mozilla Firefox 154.0.1 (64-bit)  
**Operating System:** macOS Ventura 13.7.8  
**Test Execution Period:** 11/29/26 – 12/02/26

## 2. Testing Scope

The following functional areas were covered:

- Login
- Products and Shopping Cart
- Checkout

Testing was performed according to the defined Test Plan using prepared checklists and test cases.

The project covered selected scenarios and was not intended to provide exhaustive application coverage.

## 3. Test Execution Results

### Test Cases

| Metric | Result |
|---|---:|
| Total test cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 0 |

### Checklists

| Metric | Result |
|---|---:|
| Total checklist items | 41 |
| Passed | 40 |
| Failed | 1 |
| Blocked | 0 |
| Not Run | 0 |

*Test case and checklist results are reported separately.*

## 4. Defects Identified

A total of **3 defects** were documented during testing.

| Bug ID | Description | Severity |
|---|---|---|
| BUG-001 | Product images do not match the corresponding products when logged in as problem_user. | Medium |
| BUG-002 | Price sorting (low to high) fails when selected from the sorting dropdown menu for error_user. | Medium |
| BUG-003 | Product description is missing on the product details page when logged in as error_user. | Medium |

Detailed reproduction steps, actual and expected results, and supporting screenshots are available in the Bug Reports folder.

## 5. Key Findings

- Three defects affecting product information display and sorting functionality were identified and documented.
- Some application behavior differed depending on the selected test account.
- Selected checkout scenarios, including customer information validation and order review, were tested.

## 6. Conclusion

The planned testing activities within the defined portfolio scope have been completed.

Three defects were identified and documented during test execution.

The results demonstrate practical experience in designing and executing manual test scenarios, applying selected test design techniques, and documenting software defects.

The application has not been fully tested. Additional testing would be required to assess functionality outside the defined scope, as well as performance, security, accessibility, and cross-browser compatibility.

## 7. Final Status

**Testing Status:** Completed for the defined project scope.

This report reflects only the test activities and results documented in this portfolio project. It does not represent a complete quality assessment of the SauceDemo application.
