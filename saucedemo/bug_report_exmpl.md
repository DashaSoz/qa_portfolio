# BUG-001: Products page shows the same picture for every product for problem_user.

- **Severity:** Medium
- **Environment:** Firefox 154.0.1 (64-bit), macOS Ventura 13.7.8

## Description
After logging in as problem_user, product page shows same picture for all products.

## Steps to reproduce
1. Open https://www.saucedemo.com.
2. Enter `problem_user` in the Username field.
3. Enter `secret_sauce` in the Password field.
4. Click the Login button.

## Actual result
All products show the same picture.

## Expected result
Each product has its own matching picture.

## Attachment
![Same picture for all products](bug-001.png)
