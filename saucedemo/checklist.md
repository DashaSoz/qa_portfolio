# Login checklist

Site: https://www.saucedemo.com   
Browser: Firefox Version 154.0.1 (64-bit)  
OS: Ventura 13.7.8   
Date: 11/29/2026

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | Log in with standard_user and correct password | Shop opens | Pass |
| 2 | Log in with correct username and wrong password | Error is shown | Pass |
| 3 | Log in with empty username and password | Error is shown | Pass |
| 4 | Log in with correct username and empty password | Error is shown | Pass |
| 5 | Log in with locked_out_user and correct password | Access is denied | Pass |
| 6 | Log in with STANDARD_USER and correct password | Access is denied |Pass  |
| 7 | Log in with a space before username | Access is denied | Pass |
| 8 | Log in with a space before password | Access is denied | Pass |
| 9 | Log in with performance_glitch_user | Login takes 3 seconds or less | Fail |
| 10 | Click browser "Back" after logout | Shop does not open | Pass |
