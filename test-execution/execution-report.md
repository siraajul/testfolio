# Test Execution Report

**Project:** testfolio — SauceDemo E-Commerce  
**Tester:** Sirajul Islam  
**Execution Period:** March 2026  
**Build Version:** 1.0 (Demo)

---

## Summary

| Metric | Count |
|---|---|
| Total test cases | 48 |
| Executed | 48 |
| Pass | 36 |
| Fail | 10 |
| Blocked | 2 |
| Pass rate | 75% |

---

## Results by module

| Module | Total | Pass | Fail | Blocked |
|---|---|---|---|---|
| Login & Authentication | 10 | 8 | 2 | 0 |
| User Registration | 8 | 6 | 2 | 0 |
| Product Search & Filter | 10 | 7 | 2 | 1 |
| Shopping Cart | 10 | 8 | 1 | 1 |
| Checkout Flow | 10 | 7 | 3 | 0 |
| **Total** | **48** | **36** | **10** | **2** |

---

## Bug summary

| Severity | Count | Resolved | Open |
|---|---|---|---|
| Critical | 2 | 0 | 2 |
| High | 4 | 1 | 3 |
| Medium | 4 | 2 | 2 |
| Low | 2 | 1 | 1 |
| **Total** | **12** | **4** | **8** |

---

## Exit criteria status

| Criteria | Status |
|---|---|
| All High and Critical cases executed | Pass |
| No open Critical bugs | **Fail — 2 Critical open** |
| No more than 2 open High bugs | **Fail — 3 High open** |
| Test execution report complete | Pass |

**Release recommendation:** Not ready for release. 2 Critical bugs must be resolved before sign-off.

---

## Notes

- BUG-001 (checkout bypass) is the highest priority fix — security impact
- BUG-005 (Safari mobile login) affects a significant portion of mobile users
- Blocked cases are dependent on admin panel access — descoped for this cycle
