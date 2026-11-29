# SauceDemo - Manual Test Cases

## Test Environment

- Application: SauceDemo
- URL: https://www.saucedemo.com/
- Operating System: Windows
- Browser: Google Chrome
- Test Type: Manual Functional Testing

## Test Execution Results

| ID | Test Case | User | Status |
|---|---|---|---|
| TC-001 | Successful login | standard_user | PASS |
| TC-002 | Add product to cart | standard_user | PASS |
| TC-003 | Remove product from cart | standard_user | PASS |
| TC-004 | Add two products to cart | standard_user | PASS |
| TC-005 | Sort products by price | standard_user | PASS |
| TC-006 | Successful logout | standard_user | PASS |
| TC-007 | Sort by name A-Z | problem_user | FAIL |
| TC-008 | Sort by name Z-A | problem_user | FAIL |
| TC-009 | Sort by price low to high | problem_user | FAIL |
| TC-010 | Sort by price high to low | problem_user | FAIL |

## Test Summary

- Total test cases: 10
- Passed: 6
- Failed: 4
- Blocked: 0
- Pass rate: 60%

## Related Bug Reports

- [BUG-003](../Bug-Reports/BUG-003.md)
- [BUG-004](../Bug-Reports/BUG-004.md)
- [BUG-005](../Bug-Reports/BUG-005.md)
