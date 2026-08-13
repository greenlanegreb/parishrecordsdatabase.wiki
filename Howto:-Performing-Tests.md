# PRD Testing Guide & Instructions
(Document Last Updated: 12 August 2026 at 15:53

Welcome to the testing guide for the **Parish Records Database**. This document outlines how we test new updates, bug fixes, and features to ensure everything runs smoothly before going live. Firstly, We'd like to thank you for your time and help in contributing to PRD!

As with all of PRD's Howto articles and other documentation, if you consider that something is confusing or missing, please check for an existing [issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues), if your issue is not already covered, please [raise a new issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues) by selecting the Documentation Option and we'll do our best to resolve it.

---

## 1. Before You Test (Prerequisites)
* **Environment:** Make sure you are testing on the correct staging or local URL.
* **Access:** Ensure you are logged in with the correct user role (e.g., Administrator vs. Volunteer) depending on what you are testing.
* **Check the Issue:** Look at the GitHub Issue assigned to the task to understand what specific fix or feature is being evaluated.

---

## 2. Standard Testing Checklist
When you are ready to test a ticket, run through these standard steps:

- [ ] **Functional Test:** Does the feature or fix do what it is supposed to do? 
- [ ] **Edge Cases:** What happens if you leave fields blank, enter invalid data, or try to break it?
- [ ] **UI / Visual Check:** Does it look correct on both desktop and mobile? (Check for overlapping text or misaligned buttons).
- [ ] **Permissions Check:** Can a standard user access this, or is it properly restricted?

---

## 3. How to Report Back
Once you have finished testing an issue, please update the checklist at the top of the GitHub Issue:

1. Please go to the relevant **GitHub Issue/Feature Request**.
2. Please edit the description and check off your name next to the relevant step/status, for example, in the case of ***Bugs***:

   `[x] **Fix/Code:** _(action allocated to)_ [@greenlanegreb]
   `[x] **Test/Verify:** _(action allocated to)_ [@katherinehuk]
   `[x] **Test[s] Failed:** _(action allocated to)_ [@greenlanegreb] **OR**
   `[x] **Test[s] Passed** _(action allocated to)_ [@greenlanegreb]

3. **If your test[s] pass[es]:** Please check the `Test Passed` box by putting in an X into the [] and untick the `Test/Verify` box. Please **also** add the black "Test Passed" Label.
4. **If your test[s] fail[s]:** Please check the `Test Failed` box, please leave a comment detailing what went wrong and/or (or attach a screenshot using our Bug Report template). Please **also** add the black "Test Failed" Label.
5. If you get an error please include any relevant log entry from `/logs/error_structured.log` and, if there is any additional information available from the

`Admin -> Site Settings -> Error Log tab` whilst searching for any unique error ID provided, please include that too.

Taking these steps greatly helps us with fixing issues. Thank you again for your assistance.