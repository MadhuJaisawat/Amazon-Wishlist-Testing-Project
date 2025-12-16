# TEST SCENARIOS
## Amazon Wishlist - Save for Later Feature

---

## Document Information

| Field | Value |
|-------|-------|
| **Project** | Amazon Wishlist - Save for Later Enhancement |
| **Version** | 1.0 |
| **Prepared By** | [Your Name] - Senior QA Engineer |
| **Date** | December 16, 2025 |
| **Total Scenarios** | 25 High-Level Scenarios |

---

## 1. BUTTON DISPLAY SCENARIOS

### TS-001: Verify Save for Later Button Visibility
**Priority:** P0  
**Pre-condition:** User logged in, items in cart  
**Scenario:** Validate that "Save for Later" button is displayed correctly below each cart item  
**Test Cases:** TC-001 to TC-005 (5 cases)

### TS-002: Verify Button State Based on Item Eligibility
**Priority:** P1  
**Pre-condition:** Cart contains mix of eligible and restricted items  
**Scenario:** Validate button is enabled for eligible items and disabled for restricted items  
**Test Cases:** TC-006 to TC-010 (5 cases)

---

## 2. FUNCTIONAL SCENARIOS

### TS-003: Save Single Item to Wishlist
**Priority:** P0  
**Pre-condition:** User logged in, 1 item in cart, wishlist exists  
**Scenario:** Click "Save for Later" and verify item moves from cart to wishlist successfully  
**Test Cases:** TC-011 to TC-020 (10 cases)

### TS-004: Save Multiple Items One by One
**Priority:** P0  
**Pre-condition:** User logged in, multiple items in cart  
**Scenario:** Save each item individually and verify cart updates correctly after each action  
**Test Cases:** TC-021 to TC-025 (5 cases)

### TS-005: Save Item with Quantity Greater Than 1
**Priority:** P0  
**Pre-condition:** Cart item has quantity > 1  
**Scenario:** Verify all quantities are moved to wishlist as separate entries  
**Test Cases:** TC-026 to TC-030 (5 cases)

### TS-006: Save Last Item in Cart
**Priority:** P0  
**Pre-condition:** Only 1 item in cart  
**Scenario:** Verify empty cart message displays after saving last item  
**Test Cases:** TC-031 to TC-035 (5 cases)

---

## 3. SUCCESS MESSAGE SCENARIOS

### TS-007: Verify Success Message Display
**Priority:** P0  
**Pre-condition:** User saves item successfully  
**Scenario:** Validate green banner with correct message and product name appears  
**Test Cases:** TC-036 to TC-040 (5 cases)

### TS-008: Verify Success Message Auto-Dismiss
**Priority:** P1  
**Pre-condition:** Success message displayed  
**Scenario:** Verify message auto-dismisses after 5 seconds  
**Test Cases:** TC-041 to TC-043 (3 cases)

### TS-009: Verify Success Message Manual Close
**Priority:** P1  
**Pre-condition:** Success message displayed  
**Scenario:** User clicks X button to manually close message  
**Test Cases:** TC-044 to TC-045 (2 cases)

---

## 4. CART UPDATE SCENARIOS

### TS-010: Verify Cart Total Recalculation
**Priority:** P0  
**Pre-condition:** Multiple items in cart  
**Scenario:** Validate subtotal, taxes, and shipping recalculate after item removal  
**Test Cases:** TC-046 to TC-050 (5 cases)

### TS-011: Verify Cart Item Count Update
**Priority:** P0  
**Pre-condition:** Items in cart  
**Scenario:** Verify cart icon badge count updates in header after save action  
**Test Cases:** TC-051 to TC-053 (3 cases)

---

## 5. WISHLIST UPDATE SCENARIOS

### TS-012: Verify Item Added to Wishlist
**Priority:** P0  
**Pre-condition:** User has default wishlist  
**Scenario:** Verify saved item appears in wishlist with correct details  
**Test Cases:** TC-054 to TC-058 (5 cases)

### TS-013: Verify Wishlist Item Count Update
**Priority:** P1  
**Pre-condition:** Wishlist exists  
**Scenario:** Verify wishlist count increases after save action  
**Test Cases:** TC-059 to TC-060 (2 cases)

---

## 6. ERROR HANDLING SCENARIOS

### TS-014: Network Timeout Error (ERR-WL-001)
**Priority:** P0  
**Pre-condition:** Network interruption simulated  
**Scenario:** Verify error message displays and retry mechanism works  
**Test Cases:** TC-061 to TC-063 (3 cases)

### TS-015: Item Out of Stock Error (ERR-WL-002)
**Priority:** P1  
**Pre-condition:** Item goes out of stock  
**Scenario:** Verify appropriate error message and button state  
**Test Cases:** TC-064 to TC-065 (2 cases)

### TS-016: Wishlist Full Error (ERR-WL-003)
**Priority:** P1  
**Pre-condition:** Wishlist has 1000 items  
**Scenario:** Verify error message with link to manage wishlist  
**Test Cases:** TC-066 to TC-068 (3 cases)

### TS-017: Session Expired Error (ERR-WL-004)
**Priority:** P0  
**Pre-condition:** User session times out  
**Scenario:** Verify redirect to login page with appropriate message  
**Test Cases:** TC-069 to TC-071 (3 cases)

### TS-018: Restricted Item Error (ERR-WL-005)
**Priority:** P1  
**Pre-condition:** Restricted item (e.g., Subscribe & Save)  
**Scenario:** Verify error message explaining why item cannot be saved  
**Test Cases:** TC-072 to TC-074 (3 cases)

---

## 7. BUSINESS RULES SCENARIOS

### TS-019: Guest User Attempting to Save (BR-001)
**Priority:** P0  
**Pre-condition:** User not logged in  
**Scenario:** Verify redirect to login page when guest user clicks Save for Later  
**Test Cases:** TC-075 to TC-077 (3 cases)

### TS-020: Duplicate Item in Wishlist (BR-003)
**Priority:** P1  
**Pre-condition:** Item already exists in wishlist  
**Scenario:** Verify system merges and updates "Date Added" timestamp  
**Test Cases:** TC-078 to TC-080 (3 cases)

### TS-021: Gift Item Save Handling (BR-005)
**Priority:** P1  
**Pre-condition:** Cart item has gift wrapping/message  
**Scenario:** Verify gift options removed when moving to wishlist  
**Test Cases:** TC-081 to TC-082 (2 cases)

---

## 8. CROSS-BROWSER SCENARIOS

### TS-022: Chrome Browser Compatibility
**Priority:** P0  
**Pre-condition:** Chrome 120+ browser  
**Scenario:** Execute critical test flows on Chrome  
**Test Cases:** TC-083 to TC-087 (5 cases)

### TS-023: Firefox Browser Compatibility
**Priority:** P0  
**Pre-condition:** Firefox 115+ browser  
**Scenario:** Execute critical test flows on Firefox  
**Test Cases:** TC-088 to TC-092 (5 cases)

### TS-024: Safari Browser Compatibility
**Priority:** P1  
**Pre-condition:** Safari 16+ browser  
**Scenario:** Execute critical test flows on Safari  
**Test Cases:** TC-093 to TC-097 (5 cases)

### TS-025: Mobile Web Compatibility
**Priority:** P1  
**Pre-condition:** Mobile devices (iOS/Android)  
**Scenario:** Execute critical test flows on mobile browsers  
**Test Cases:** TC-098 to TC-102 (5 cases)

---

## 9. PERFORMANCE SCENARIOS

### TS-026: Response Time Validation
**Priority:** P1  
**Pre-condition:** Normal load conditions  
**Scenario:** Verify Save for Later action completes within 2 seconds  
**Test Cases:** TC-103 to TC-105 (3 cases)

### TS-027: Concurrent User Testing
**Priority:** P1  
**Pre-condition:** Multiple users saving simultaneously  
**Scenario:** Verify system handles 1000+ concurrent save actions  
**Test Cases:** TC-106 to TC-107 (2 cases)

---

## 10. SECURITY SCENARIOS

### TS-028: Authentication Validation
**Priority:** P0  
**Pre-condition:** Valid and invalid user sessions  
**Scenario:** Verify system validates session tokens before processing  
**Test Cases:** TC-108 to TC-110 (3 cases)

### TS-029: CSRF Token Validation
**Priority:** P0  
**Pre-condition:** API requests with/without CSRF tokens  
**Scenario:** Verify CSRF protection is properly implemented  
**Test Cases:** TC-111 to TC-112 (2 cases)

---

## 11. API INTEGRATION SCENARIOS

### TS-030: Valid API Request
**Priority:** P0  
**Pre-condition:** Valid cart item and user session  
**Scenario:** Verify API returns 200 status with correct response  
**Test Cases:** TC-113 to TC-115 (3 cases)

### TS-031: Invalid API Request
**Priority:** P0  
**Pre-condition:** Invalid cart item ID  
**Scenario:** Verify API returns 400 status with error message  
**Test Cases:** TC-116 to TC-118 (3 cases)

### TS-032: API Authorization
**Priority:** P0  
**Pre-condition:** Unauthorized user  
**Scenario:** Verify API returns 401 status for unauthorized requests  
**Test Cases:** TC-119 to TC-120 (2 cases)

---

## 12. ACCESSIBILITY SCENARIOS

### TS-033: Keyboard Navigation
**Priority:** P1  
**Pre-condition:** User navigates using keyboard only  
**Scenario:** Verify all functionality accessible via Tab, Enter, Esc keys  
**Test Cases:** TC-121 to TC-123 (3 cases)

### TS-034: Screen Reader Compatibility
**Priority:** P1  
**Pre-condition:** Screen reader enabled (JAWS/NVDA)  
**Scenario:** Verify all elements properly announced  
**Test Cases:** TC-124 to TC-126 (3 cases)

---

## SCENARIO SUMMARY

| Category | # Scenarios | # Test Cases | Priority |
|----------|-------------|--------------|----------|
| Button Display | 2 | 10 | P0-P1 |
| Functional | 4 | 25 | P0 |
| Success Messages | 3 | 10 | P0-P1 |
| Cart/Wishlist Updates | 3 | 10 | P0-P1 |
| Error Handling | 5 | 15 | P0-P1 |
| Business Rules | 3 | 8 | P0-P1 |
| Cross-Browser | 4 | 20 | P0-P1 |
| Performance | 2 | 5 | P1 |
| Security | 2 | 5 | P0 |
| API | 3 | 9 | P0 |
| Accessibility | 2 | 6 | P1 |
| **Total** | **33** | **123** | - |

---

**Note:** Additional exploratory test cases bring total to 150+ test cases.

---

