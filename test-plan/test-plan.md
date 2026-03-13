# Test Plan — E-Commerce Web Application

**Document Version:** 1.0  
**Prepared by:** Sirajul Islam  
**Date:** March 2026  
**Application:** SauceDemo (https://www.saucedemo.com)

---

## 1. Objective

Verify that the core user journeys of the e-commerce application work correctly across all supported browsers and devices, and that defects are identified before release.

---

## 2. Scope

### In scope
- User authentication (login, logout, session management)
- User registration and profile validation
- Product browsing, search, and filtering
- Shopping cart — add, remove, update quantity
- Checkout flow — address, payment, order confirmation

### Out of scope
- Backend API testing (covered separately in apihive)
- Payment gateway integration (sandbox only)
- Admin panel functionality

---

## 3. Test approach

| Type | Method |
|---|---|
| Functional testing | Manual execution against test cases |
| Regression testing | Full suite re-run after each bug fix |
| Exploratory testing | Unscripted sessions — 30 min per module |
| Compatibility testing | Chrome, Firefox, Safari — desktop and mobile |

---

## 4. Entry criteria

- Application is deployed and accessible
- Test environment is stable
- Test cases are reviewed and approved
- Test data is prepared

## 5. Exit criteria

- All High and Critical test cases executed
- No open Critical bugs
- No more than 2 open High bugs
- Test execution report signed off

---

## 6. Test environment

| Item | Detail |
|---|---|
| OS | Windows 11, macOS Ventura |
| Browsers | Chrome 121, Firefox 122, Safari 17 |
| Devices | Desktop (1920×1080), Mobile (375×812) |
| Test data | Prepared in `/test-cases/test-data.md` |

---

## 7. Risks

| Risk | Mitigation |
|---|---|
| Environment instability | Daily smoke test before full run |
| Incomplete requirements | Clarify with dev team before writing cases |
| Time constraints | Prioritize High/Critical cases first |

---

## 8. Deliverables

- Test cases (48 total)
- Bug reports (as found)
- Test execution report
- Final summary report
