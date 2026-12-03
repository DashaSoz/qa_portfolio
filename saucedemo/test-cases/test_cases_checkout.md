# SauceDemo test cases — Checkout

- Browser: Firefox 154.0.1 (64-bit)
- OS: macOS Ventura 13.7.8
- Date: 11/29/2026

## TC-CHK-001: Verify successful order completion

**Precondition:** 
- The user is logged in as `standard_user`.
- The cart is empty.

**Steps:**
1. Click Add to cart for any product.
2. Click the cart icon.
3. Click the Checkout button.
4. Enter `Test` in First Name, `User` in Last Name, `12345` in Postal Code.
5. Click Continue.
6. Click Finish.

**Expected result:** A confirmation page about the completed order is displayed.

**Actual result:** The completed order confirmation page is displayed.

**Status:** Pass

### TC-CHK-002: Verify canceling checkout from the Overview page

**Preconditions:**
- User is logged in as `standard_user`.
- At least one product has been added to the shopping cart.
- User has completed the checkout information form and is on the Checkout: Overview page.

**Steps:**
1. Click the Cancel button.
2. Verify the page displayed after cancellation.
3. Open the shopping cart.

**Expected Result:**
- User is redirected to the Products page.
- The order is not completed.
- The product added before checkout is still present in the shopping cart.

**Actual result:** 
- User is redirected to the Products page.
- The order is not completed.
- The product added before checkout is still present in the shopping cart.

**Status:** Pass
  
  
## TC-CHK-003: Verify checkout with an empty First Name field.

**Precondition:** 
- The user is logged in as `standard_user`.
- One product is in the cart.

**Steps:**
1. Click the cart icon.
2. Click the Checkout button.
3. Leave First Name empty.
4. Enter `User` in Last Name
5. Enter `12345` in Postal Code.
6. Click Continue.
  
**Expected result:** 
The user remains on the Checkout: Your Information page.
An error message indicating that the First Name field is required is displayed.

**Actual result:** The user remains on the Checkout: Your Information page. "Error: First Name is required" message is displayed

**Status:** Pass
