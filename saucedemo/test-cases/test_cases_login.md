# Login test cases

- Browser: Firefox 154.0.1 (64-bit)
- OS: macOS Ventura 13.7.8
- Date: 11/29/2026

## TC-01: Successful login

**Precondition:** The login page https://www.saucedemo.com is open.

**Steps:**
1. Enter `standard_user` in the Username field.
2. Enter `secret_sauce` in the Password field.
3. Click the Login button.

**Expected result:** The Products page opens.

**Actual result:** The Products page opens.

**Status:** Pass  

## TC-02: Login with incorrect password

**Precondition:** The login page https://www.saucedemo.com is open.

**Steps:**
1. Enter `standard_user` in the Username field.
2. Enter any wrong password in the Password field.
3. Click the Login button.

**Expected result:** The user is not logged in. An error message is displayed.

**Actual result:** The user is not logged in. Message: "Epic sadface: Username and password do not match any user in this service" is displayed

**Status:** Pass

## TC-03: Login with locked out user

**Precondition:** The login page https://www.saucedemo.com is open.

**Steps:**
1. Enter `locked_out_user` in the Username field.
2. Enter `secret_sauce` in the Password field.
3. Click the Login button.

**Expected result:** The user is not logged in. An error message is displayed.

**Actual result:** The user is not logged in. Message: "Epic sadface: Sorry, this user has been locked out." is displayed

**Status:** Pass
