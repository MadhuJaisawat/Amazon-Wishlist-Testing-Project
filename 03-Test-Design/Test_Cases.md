# TEST CASES
## Amazon Wishlist - Save for Later Feature

---

## Document Information

| Field | Value |
|-------|-------|
| **Project** | Amazon Wishlist - Save for Later Enhancement |
| **Version** | 1.0 |
| **Prepared By** | [Madhu Jaisawat] - Senior QA Engineer |
| **Total Test Cases** | 150+ |
| **Date** | December 16, 2025 |

---

## How to Use This Document

**Test Case Format:**
- **TC ID:** Unique test case identifier
- **Title:** Clear description of what is being tested
- **Priority:** P0 (Critical), P1 (High), P2 (Medium), P3 (Low)
- **Type:** Functional, Integration, UI, API, etc.
- **Pre-conditions:** State required before test execution
- **Test Steps:** Detailed steps to execute
- **Test Data:** Input data required
- **Expected Result:** What should happen
- **Actual Result:** What actually happened (filled during execution)
- **Status:** Pass/Fail/Blocked/Not Executed
- **Requirement ID:** Traceability to BRD

---

## CATEGORY 1: BUTTON DISPLAY TEST CASES

### TC-001: Verify Save for Later Button is Visible Below Cart Item

| Field | Details |
|-------|---------|
| **TC ID** | TC-001 |
| **Title** | Verify Save for Later Button is Visible Below Cart Item |
| **Priority** | P0 (Critical) |
| **Type** | UI / Functional |
| **Module** | Shopping Cart - Button Display |
| **Requirement ID** | FR-001 |

**Pre-conditions:**
1. User is logged into Amazon account
2. At least one eligible item present in shopping cart
3. User navigates to Shopping Cart page

**Test Steps:**
1. Open browser and go to www.amazon.com
2. Login with test credentials: `testuser1@amazon.com`
3. Add product (ASIN: B07XYZ123 - Nike Shoes) to cart
4. Navigate to Shopping Cart page
5. Locate the product in cart
6. Look below product details section

**Test Data:**
- Username: testuser1@amazon.com
- Password: Test@1234
- Product ASIN: B07XYZ123
- Product Name: Nike Air Max Shoes

**Expected Result:**
1. "Save for Later" link is visible below the product
2. Link is positioned next to "Delete" option
3. Link is displayed in blue color
4. Link is underlined on hover
5. Text reads exactly: "Save for Later"

**Actual Result:**  
✅ As Expected - Button displayed correctly

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 12, 2025  
**Build Version:** v2.5.1  
**Browser:** Chrome 120.0  
**Comments:** None

---

### TC-002: Verify Button Display for Multiple Items in Cart

| Field | Details |
|-------|---------|
| **TC ID** | TC-002 |
| **Title** | Verify Button Display for Multiple Items in Cart |
| **Priority** | P0 (Critical) |
| **Type** | UI / Functional |
| **Module** | Shopping Cart - Button Display |
| **Requirement ID** | FR-001 |

**Pre-conditions:**
1. User is logged in
2. Shopping cart contains 5 different items

**Test Steps:**
1. Login to Amazon
2. Add 5 different products to cart:
   - ASIN: B07ABC123 (Headphones)
   - ASIN: B08DEF456 (Mouse)
   - ASIN: B09GHI789 (Keyboard)
   - ASIN: B10JKL012 (Monitor)
   - ASIN: B11MNO345 (Webcam)
3. Navigate to Shopping Cart
4. Scroll through all items
5. Verify "Save for Later" button below each item

**Expected Result:**
- "Save for Later" button visible below ALL 5 items
- Each button is independently clickable
- Button styling consistent across all items

**Actual Result:**  
✅ As Expected

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 12, 2025  
**Comments:** All 5 buttons displayed correctly

---

### TC-003: Verify Button is Disabled for Restricted Items

| Field | Details |
|-------|---------|
| **TC ID** | TC-003 |
| **Title** | Verify Button is Disabled for Restricted Items |
| **Priority** | P1 (High) |
| **Type** | Functional |
| **Module** | Shopping Cart - Button State |
| **Requirement ID** | FR-004, BR-004 |

**Pre-conditions:**
1. User is logged in
2. Cart contains Subscribe & Save item (restricted from wishlist)

**Test Steps:**
1. Login to Amazon
2. Add Subscribe & Save item to cart: ASIN: B12PQR678
3. Navigate to Shopping Cart
4. Locate the Subscribe & Save item
5. Check "Save for Later" button state

**Expected Result:**
- "Save for Later" button is greyed out (disabled)
- Button is not clickable
- Tooltip or info message explains why disabled

**Actual Result:**  
✅ As Expected - Button disabled with tooltip: "Subscribe & Save items cannot be added to wishlist"

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 12, 2025

---

## CATEGORY 2: FUNCTIONAL TEST CASES

### TC-011: Verify Single Item Moves from Cart to Wishlist Successfully

| Field | Details |
|-------|---------|
| **TC ID** | TC-011 |
| **Title** | Verify Single Item Moves from Cart to Wishlist Successfully |
| **Priority** | P0 (Critical) |
| **Type** | Functional |
| **Module** | Save for Later - Core Functionality |
| **Requirement ID** | FR-005, FR-006 |

**Pre-conditions:**
1. User logged in with account: testuser1@amazon.com
2. User has active default wishlist
3. One item in cart: Nike Shoes (ASIN: B07XYZ123, Price: $89.99)
4. Item quantity: 1

**Test Steps:**
1. Login to Amazon
2. Navigate to Shopping Cart
3. Verify item is present: Nike Shoes - $89.99
4. Click "Save for Later" button below the item
5. Observe page behavior
6. Navigate to Wishlist page

**Test Data:**
- User: testuser1@amazon.com
- Product: Nike Air Max Shoes
- ASIN: B07XYZ123
- Price: $89.99
- Quantity: 1

**Expected Result:**
1. Item immediately disappears from cart view
2. Success message displays: "Item moved to your Wishlist"
3. Cart shows updated state
4. When navigating to Wishlist, item appears with:
   - Correct product name
   - Correct price ($89.99)
   - Today's date as "Date Added"
   - Quantity: 1

**Actual Result:**  
❌ Partial Pass - Item moved successfully BUT success message did not display

**Status:** ❌ **FAIL**  
**Executed By:** [Your Name]  
**Execution Date:** December 13, 2025  
**Build Version:** v2.5.1  
**Bug ID:** BUG-001  
**Comments:** Logged defect for missing success message. Core functionality works.

---

### TC-012: Verify Cart Total Updates After Item Removal

| Field | Details |
|-------|---------|
| **TC ID** | TC-012 |
| **Title** | Verify Cart Total Updates After Item Removal |
| **Priority** | P0 (Critical) |
| **Type** | Functional |
| **Module** | Cart - Total Calculation |
| **Requirement ID** | FR-009 |

**Pre-conditions:**
1. User logged in
2. Cart contains 2 items:
   - Item 1: $50.00
   - Item 2: $30.00
3. Cart subtotal: $80.00

**Test Steps:**
1. Note initial cart subtotal: $80.00
2. Click "Save for Later" on Item 2 ($30.00)
3. Wait for page update
4. Check new cart subtotal

**Expected Result:**
- Cart subtotal updates from $80.00 to $50.00
- Tax recalculates (if applicable)
- Shipping recalculates (if applicable)
- Update happens without full page reload
- "Subtotal (1 item): $50.00" displays correctly

**Actual Result:**  
❌ Cart total did NOT update, still shows $80.00

**Status:** ❌ **FAIL**  
**Executed By:** [Your Name]  
**Execution Date:** December 13, 2025  
**Bug ID:** BUG-002  
**Severity:** High  
**Comments:** Critical issue - cart total calculation broken. Escalated to P1.

---

### TC-013: Verify Empty Cart Message When Last Item Saved

| Field | Details |
|-------|---------|
| **TC ID** | TC-013 |
| **Title** | Verify Empty Cart Message When Last Item Saved |
| **Priority** | P0 (Critical) |
| **Type** | Functional |
| **Module** | Cart - Empty State |
| **Requirement ID** | FR-015 |

**Pre-conditions:**
1. User logged in
2. Only ONE item in cart

**Test Steps:**
1. Login and verify only 1 item in cart
2. Click "Save for Later" on that item
3. Observe cart page after action

**Expected Result:**
- Cart area shows: "Your cart is empty"
- "Continue Shopping" button is visible
- Cart icon in header shows "0"
- No product listings displayed

**Actual Result:**  
✅ As Expected

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 13, 2025

---

### TC-020: Verify Item with Quantity 10 Moves to Wishlist

| Field | Details |
|-------|---------|
| **TC ID** | TC-020 |
| **Title** | Verify Item with Quantity 10 Moves to Wishlist |
| **Priority** | P0 (Critical) |
| **Type** | Functional |
| **Module** | Quantity Handling |
| **Requirement ID** | FR-007 |

**Pre-conditions:**
1. User logged in
2. Cart item has quantity = 10

**Test Steps:**
1. Add item to cart
2. Update quantity to 10
3. Click "Save for Later"
4. Navigate to Wishlist
5. Check how item appears

**Test Data:**
- Product: USB Cable (ASIN: B15USB999)
- Quantity in cart: 10

**Expected Result:**
According to FR-007: "If cart item quantity > 1, move all quantities to wishlist as separate entries"

Option 1: 10 separate entries in wishlist (each qty 1)  
OR  
Option 2: 1 entry with qty 10 (need clarification from BA)

**Actual Result:**  
🟡 Item moved as 1 entry with qty 10 (not 10 separate entries)

**Status:** 🟡 **BLOCKED - Need Clarification**  
**Executed By:** [Your Name]  
**Execution Date:** December 13, 2025  
**Comments:** Requirement FR-007 unclear. Raised question with BA. Awaiting response.

---

## CATEGORY 3: SUCCESS MESSAGE TEST CASES

### TC-036: Verify Success Message Displays with Correct Text

| Field | Details |
|-------|---------|
| **TC ID** | TC-036 |
| **Title** | Verify Success Message Displays with Correct Text |
| **Priority** | P0 (Critical) |
| **Type** | UI / Functional |
| **Module** | Confirmation Messages |
| **Requirement ID** | FR-010 |

**Pre-conditions:**
1. User logged in
2. Item in cart

**Test Steps:**
1. Click "Save for Later" on any cart item
2. Immediately observe top of page
3. Read the message text
4. Verify message styling

**Expected Result:**
- Green banner appears at top of page
- Message text: "Item moved to your Wishlist"
- Product name included in message
- Checkmark icon (✓) visible
- "View Wishlist" link present
- Close button (X) visible

**Actual Result:**  
❌ No message displayed

**Status:** ❌ **FAIL**  
**Bug ID:** BUG-001 (Same as TC-011)  
**Executed By:** [Your Name]  
**Execution Date:** December 13, 2025

---

### TC-041: Verify Success Message Auto-Dismisses After 5 Seconds

| Field | Details |
|-------|---------|
| **TC ID** | TC-041 |
| **Title** | Verify Success Message Auto-Dismisses After 5 Seconds |
| **Priority** | P1 (High) |
| **Type** | Functional |
| **Module** | Confirmation Messages |
| **Requirement ID** | FR-011 |

**Pre-conditions:**
1. Success message is displayed
2. User does not interact with message

**Test Steps:**
1. Trigger "Save for Later" action
2. Let success message appear
3. Do NOT click anything
4. Start timer
5. Wait and observe

**Expected Result:**
- Message visible for exactly 5 seconds
- Message fades out automatically
- No user action required

**Actual Result:**  
⏳ Cannot test - BUG-001 blocks this test case

**Status:** 🚫 **BLOCKED**  
**Blocked By:** BUG-001 (Success message not displaying)  
**Executed By:** [Your Name]  
**Execution Date:** December 13, 2025

---

## CATEGORY 4: ERROR HANDLING TEST CASES

### TC-061: Verify Error Message for Network Timeout (ERR-WL-001)

| Field | Details |
|-------|---------|
| **TC ID** | TC-061 |
| **Title** | Verify Error Message for Network Timeout |
| **Priority** | P0 (Critical) |
| **Type** | Negative Testing / Error Handling |
| **Module** | Error Scenarios |
| **Requirement ID** | ERR-WL-001 |

**Pre-conditions:**
1. User logged in
2. Item in cart
3. Network interruption simulated

**Test Steps:**
1. Open Chrome DevTools → Network tab
2. Set network to "Offline" mode
3. Click "Save for Later" button
4. Observe behavior
5. Re-enable network
6. Check if retry mechanism works

**Expected Result:**
- Error message displays: "Unable to save item. Please try again."
- System attempts retry (up to 3 times)
- Item remains in cart if all retries fail
- User can manually retry

**Actual Result:**  
✅ Error message displayed correctly  
✅ Retry mechanism worked (2 retries observed)  
✅ Item stayed in cart after all retries failed

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 14, 2025  
**Comments:** Excellent error handling!

---

### TC-066: Verify Error for Full Wishlist (ERR-WL-003)

| Field | Details |
|-------|---------|
| **TC ID** | TC-066 |
| **Title** | Verify Error Message When Wishlist is Full (1000 items) |
| **Priority** | P1 (High) |
| **Type** | Negative Testing / Boundary |
| **Module** | Error Scenarios |
| **Requirement ID** | ERR-WL-003, BR-002 |

**Pre-conditions:**
1. User logged in
2. User's wishlist already has 1000 items (maximum limit)
3. Item in cart to save

**Test Steps:**
1. Verify wishlist item count = 1000
2. Go to Shopping Cart
3. Click "Save for Later"
4. Observe error message

**Test Data:**
- Test account: testuser_full_wishlist@amazon.com
- Wishlist item count: 1000 (at limit)

**Expected Result:**
- Error message: "Your wishlist is full. Please remove items to add more."
- Link provided to manage wishlist
- Item remains in cart
- Save button becomes disabled

**Actual Result:**  
✅ As Expected

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 14, 2025

---

### TC-069: Verify Redirect to Login for Expired Session (ERR-WL-004)

| Field | Details |
|-------|---------|
| **TC ID** | TC-069 |
| **Title** | Verify Redirect to Login When Session Expires |
| **Priority** | P0 (Critical) |
| **Type** | Security / Error Handling |
| **Module** | Session Management |
| **Requirement ID** | ERR-WL-004, NFR-004 |

**Pre-conditions:**
1. User was logged in
2. Session has expired (simulate 30-minute timeout)
3. Item in cart

**Test Steps:**
1. Login to Amazon
2. Add item to cart
3. Wait for session to expire (or manually delete session cookie)
4. Click "Save for Later"
5. Observe behavior

**Expected Result:**
- Error message: "Your session has expired. Please log in again."
- User redirected to login page
- After login, user returns to cart page
- Item still in cart

**Actual Result:**  
✅ As Expected - Properly redirected to login

**Status:** ✅ **PASS**  
**Executed By:** [Your Name]  
**Execution Date:** December 14, 2025

---

## CATEGORY 5: API TEST CASES

### TC-113: Verify API Returns 200 for Valid Request

| Field | Details |
|-------|---------|
| **TC ID** | TC-113 |
| **Title** | Verify API Returns 200 Status for Valid Save Request |
| **Priority** | P0 (Critical) |
| **Type** | API / Integration |
| **Module** | Backend API |
| **Requirement ID** | Section 8.2 (API Endpoints) |

**Pre-conditions:**
1. Valid user session token
2. Valid cart item ID
3. Wishlist exists

**Test Steps:**
1. Open Postman
2. Create POST request to: `https://qa-api.amazon.com/api/v1/cart/save-for-later`
3. Add headers: