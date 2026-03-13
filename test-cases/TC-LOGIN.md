# Test Cases — Login Module

**Module:** Login & Authentication  
**Tester:** Sirajul Islam  
**Total Cases:** 10  

---

## TC-LOGIN-001
| Field | Detail |
|---|---|
| **Test Title** | Valid login with correct credentials |
| **Priority** | High |
| **Precondition** | User account exists. Navigate to login page. |
| **Steps** | 1. Enter valid username: `standard_user` 2. Enter valid password: `secret_sauce` 3. Click Login button |
| **Expected** | User is redirected to product listing page. Username visible in header. |
| **Status** | Pass |

---

## TC-LOGIN-002
| Field | Detail |
|---|---|
| **Test Title** | Login with incorrect password |
| **Priority** | High |
| **Precondition** | Navigate to login page. |
| **Steps** | 1. Enter valid username: `standard_user` 2. Enter wrong password: `wrongpass` 3. Click Login |
| **Expected** | Error message displayed: "Username and password do not match." Login page remains. |
| **Status** | Pass |

---

## TC-LOGIN-003
| Field | Detail |
|---|---|
| **Test Title** | Login with empty username field |
| **Priority** | High |
| **Precondition** | Navigate to login page. |
| **Steps** | 1. Leave username blank 2. Enter valid password 3. Click Login |
| **Expected** | Validation error: "Username is required." |
| **Status** | Pass |

---

## TC-LOGIN-004
| Field | Detail |
|---|---|
| **Test Title** | Login with empty password field |
| **Priority** | High |
| **Precondition** | Navigate to login page. |
| **Steps** | 1. Enter valid username 2. Leave password blank 3. Click Login |
| **Expected** | Validation error: "Password is required." |
| **Status** | Pass |

---

## TC-LOGIN-005
| Field | Detail |
|---|---|
| **Test Title** | Login with both fields empty |
| **Priority** | Medium |
| **Precondition** | Navigate to login page. |
| **Steps** | 1. Leave both fields blank 2. Click Login |
| **Expected** | Validation error shown for username field first. |
| **Status** | Pass |

---

## TC-LOGIN-006
| Field | Detail |
|---|---|
| **Test Title** | Login with locked out user account |
| **Priority** | High |
| **Precondition** | Use locked account credentials. |
| **Steps** | 1. Enter username: `locked_out_user` 2. Enter password: `secret_sauce` 3. Click Login |
| **Expected** | Error message: "Sorry, this user has been locked out." |
| **Status** | Pass |

---

## TC-LOGIN-007
| Field | Detail |
|---|---|
| **Test Title** | SQL injection attempt in username field |
| **Priority** | High |
| **Precondition** | Navigate to login page. |
| **Steps** | 1. Enter `' OR '1'='1` in username 2. Enter any password 3. Click Login |
| **Expected** | Login fails. No database error exposed. Generic error message shown. |
| **Status** | Pass |

---

## TC-LOGIN-008
| Field | Detail |
|---|---|
| **Test Title** | Session persists after page refresh |
| **Priority** | Medium |
| **Precondition** | User is logged in. |
| **Steps** | 1. Login successfully 2. Press F5 / refresh browser |
| **Expected** | User remains logged in. Redirected back to product page. |
| **Status** | Pass |

---

## TC-LOGIN-009
| Field | Detail |
|---|---|
| **Test Title** | Logout clears session |
| **Priority** | High |
| **Precondition** | User is logged in. |
| **Steps** | 1. Click hamburger menu 2. Click Logout 3. Press browser back button |
| **Expected** | User is returned to login page. Cannot access product page via back button. |
| **Status** | Pass |

---

## TC-LOGIN-010
| Field | Detail |
|---|---|
| **Test Title** | Password field masks input |
| **Priority** | Low |
| **Precondition** | Navigate to login page. |
| **Steps** | 1. Click into password field 2. Type any characters |
| **Expected** | Characters display as dots/asterisks. Password not visible in plain text. |
| **Status** | Pass |
