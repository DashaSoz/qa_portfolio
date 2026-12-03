# Product and cart test cases examples

- Browser: Firefox 154.0.1 (64-bit)
- OS: macOS Ventura 13.7.8
- Date: 11/29/2026

## TC-PR-001: Verify product sorting by ascending price 

**Precondition:** 
- User standard_user is logged in to https://www.saucedemo.com.
- Product page is displayed.

**Steps:**
1. Open filter dropdown menu.
2. Press Price(low to high) option.

**Expected result:** Products are displayed in ascending order of price, from the lowest-priced product to the highest-priced product.

**Actual result:** Products are displayed in ascending order of price.

**Status:** Pass  

## TC-PR-002: Verify product sorting by Name (A to Z)

**Precondition:** 
- User standard_user is logged in to https://www.saucedemo.com.
- Product page is displayed.

**Steps:**
1. Open the sort dropdown menu.
2. Select `Name (A to Z)`.

**Expected Result:**
Products are displayed in alphabetical order, from A to Z.

**Actual Result:**
Products are displayed in alphabetical order, from A to Z.

**Status:** Pass

## TC-PR-003: Verify adding a product to the cart

**Precondition:** 
- User standard_user is logged in to https://www.saucedemo.com.
- Product page is displayed.
- Shopping cart is empty.

**Steps:**
1. Locate the Sauce Labs Backpack product.
2. Click the `Add to cart` button.
3. Verify the button label.
4. Verify the shopping cart counter.

**Expected Result:**
- The product is added to the shopping cart.
- The button label changes from `Add to cart` to `Remove`.
- The shopping cart counter displays `1`.

**Actual Result:**
- The product is added to the shopping cart.
- The button label changes to `Remove`.
- The shopping cart counter displays `1`.

**Status:** Pass

## TC-PR-004: Verify removing a product from the cart

**Precondition:** 
- User standard_user is logged in to https://www.saucedemo.com. 
- Product page is displayed.
- Sauce Labs Backpack has been added to the shopping cart.
  
**Steps:**
1. Locate the Sauce Labs Backpack product.
2. Click the `Remove` button.
3. Verify the button label.
4. Verify the shopping cart counter.

**Expected Result:**
- The product is removed from the shopping cart.
- The button label changes from `Remove` to `Add to cart`.
- The shopping cart counter is no longer displayed.

**Actual Result:**
- The product is removed from the shopping cart.
- The button label changes to `Add to cart`.
- The shopping cart counter is no longer displayed.

**Status:** Pass
