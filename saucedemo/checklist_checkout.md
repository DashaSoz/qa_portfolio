# Checkout checklist

Site: https://www.saucedemo.com  
Browser: Firefox Version 154.0.1 (64-bit)  
OS: macOS Ventura 13.7.8  
Date: 12/02/2026

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | Click Checkout with a product in the cart | Checkout: Your Information page is displayed | Pass |
| 2 | Verify the checkout form fields | First Name, Last Name and Postal Code fields are displayed |  Pass |
| 3 | Submit the form with an empty First Name | An error message indicates that First Name is required | Pass |
| 4 | Submit the form with an empty Last Name | An error message indicates that Last Name is required | Pass |
| 5 | Submit the form with an empty Postal Code | An error message indicates that Postal Code is required | Pass |
| 6 | Submit the form with all required fields filled with valid data | User is redirected to the Checkout: Overview page | Pass |
| 7 | Verify product information on the Overview page | Product names, quantities and prices match the items in the cart | Pass |
| 8 | Verify the Item total | Item total equals the sum of the prices of all products in the order | Pass |
| 9 | Verify the Tax amount | Tax is calculated correctly based on the Item total | Pass |
| 10 | Verify the Total amount | Total equals Item total plus Tax | Pass |
| 11 | Click Finish on the Overview page | Order is completed and the Checkout: Complete page is displayed | Pass |
| 12 | Verify the order confirmation page | A confirmation message indicates that the order has been successfully placed | Pass |
