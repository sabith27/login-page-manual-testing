# 🔐 Login Page Manual Testing Project

## 📌 Project Overview
This project demonstrates **manual testing of a login page** to validate functionality, UI, and security aspects.  
The testing ensures that the login system works correctly under various scenarios.

---

## 🎯 Objective
- Verify login functionality with valid and invalid inputs
- Validate UI elements and error messages
- Identify defects and report bugs
- Ensure basic security checks

---

## 🧪 Testing Details

- **Testing Type:** Functional, Negative, UI, Security Testing
- **Tools Used:** MS Excel, Browser DevTools
- **Environment:** Chrome Browser | Windows 10

---

## 📊 Test Summary

- **Total Test Cases:** 18  
- **Executed:** 18  
- **Passed:** 16  
- **Failed:** 2  
- **Bugs Reported:** 2  
  - High Severity: 1  
  - Low Severity: 1  

---

## 📂 Test Coverage

- ✔️ Valid Login  
- ✔️ Invalid Login  
- ✔️ Blank Fields  
- ✔️ Error Messages  
- ✔️ UI Validation  
- ✔️ Logout Functionality  
- ✔️ Security Testing  

---

## 🧾 Sample Test Cases

| TC ID  | Description                                      | Status |
|--------|--------------------------------------------------|--------|
| TC_001 | Login with valid username and password           | Pass   |
| TC_004 | Login with empty fields                          | Pass   |
| TC_008 | Password field masking validation                | Pass   |
| TC_017 | Login with leading/trailing spaces in username   | Fail   |
| TC_018 | Access secure page after logout (back button)    | Fail   |

---

## 🐞 Bug Reports

### 🔴 BG_002 (High Severity)
- **Issue:** Secure page accessible after logout using browser back button  
- **Expected:** User should not access secure page after logout  
- **Actual:** Session not invalidated properly  

### 🟡 BG_001 (Low Severity)
- **Issue:** Username field does not handle leading/trailing spaces  
- **Expected:** Spaces should be trimmed or handled  
- **Actual:** Login fails  

---

## 📌 Notes
This project focuses on manual testing documentation including test cases and bug reports. Screenshots are not included, as the main objective is to demonstrate testing knowledge and process.

## 📌 Conclusion
Out of 18 test cases, 16 passed and 2 failed.  
The identified bugs include:
- Session handling issue (High Severity)
- Input validation issue (Low Severity)

These issues should be resolved before production release.

---

## 📁 Project Structure
