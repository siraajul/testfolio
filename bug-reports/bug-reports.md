# Bug Reports — E-Commerce Application

**Project:** testfolio — SauceDemo  
**Tester:** Sirajul Islam  
**Total Bugs:** 12  

---

## BUG-001

| Field | Detail |
|---|---|
| **Title** | Checkout completes without entering payment details |
| **Severity** | Critical |
| **Priority** | High |
| **Module** | Checkout |
| **Reported by** | Sirajul Islam |
| **Date** | March 2026 |
| **Status** | Open |

**Environment**
- Browser: Chrome 121
- OS: Windows 11
- URL: https://www.saucedemo.com/checkout-step-two.html

**Steps to Reproduce**
1. Login with `standard_user` / `secret_sauce`
2. Add any product to cart
3. Click Checkout
4. Enter first name, last name, zip code on Step 1
5. Click Continue — skip payment details page
6. Directly navigate to `/checkout-complete.html` via URL bar

**Expected Result**  
System should not allow order completion without valid payment. User should be redirected back to checkout flow.

**Actual Result**  
Order confirmation page loads successfully. "Thank you for your order" message displayed. No payment details were entered.

**Attachments**  
`bug-001-screenshot.png` (not included in this demo — would be attached in real Jira ticket)

---

## BUG-002

| Field | Detail |
|---|---|
| **Title** | Cart item count badge does not update after removing item |
| **Severity** | High |
| **Priority** | High |
| **Module** | Shopping Cart |
| **Status** | Open |

**Environment**
- Browser: Firefox 122
- OS: Windows 11

**Steps to Reproduce**
1. Login and add 3 items to cart
2. Verify cart badge shows "3"
3. Go to cart page
4. Remove one item using Remove button
5. Observe cart badge in header

**Expected Result**  
Cart badge updates to "2" immediately after removal.

**Actual Result**  
Cart badge still shows "3" until page is manually refreshed.

---

## BUG-003

| Field | Detail |
|---|---|
| **Title** | Product sort order resets after navigating back from product detail |
| **Severity** | Medium |
| **Priority** | Medium |
| **Module** | Product Search & Filter |
| **Status** | Open |

**Steps to Reproduce**
1. Login and go to product listing
2. Sort by "Price (low to high)"
3. Click on any product to view details
4. Click browser Back button

**Expected Result**  
Products remain sorted by "Price (low to high)".

**Actual Result**  
Sort resets to default order (A to Z). User loses their selected sort preference.

---

## BUG-004

| Field | Detail |
|---|---|
| **Title** | Special characters in search field cause blank results with no error message |
| **Severity** | Medium |
| **Priority** | Low |
| **Module** | Product Search |
| **Status** | Open |

**Steps to Reproduce**
1. Login
2. In search/filter area, enter `<>@#$%`
3. Observe results

**Expected Result**  
Either relevant results shown, or a clear "No results found" message displayed.

**Actual Result**  
Page shows blank product area with no message. User does not know if search failed or no products exist.

---

## BUG-005

| Field | Detail |
|---|---|
| **Title** | Login button unresponsive on Safari mobile when keyboard is open |
| **Severity** | High |
| **Priority** | Medium |
| **Module** | Login |
| **Environment** | Safari 17 · iPhone 14 (375×812) |
| **Status** | Open |

**Steps to Reproduce**
1. Open app on Safari mobile
2. Tap username field — keyboard opens
3. Enter username and password
4. Tap Login button without dismissing keyboard

**Expected Result**  
Login processes normally.

**Actual Result**  
Login button tap registers but nothing happens. Must dismiss keyboard first then tap Login.
