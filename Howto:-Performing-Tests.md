# PRD Testing Guide & Instructions
(Document Last Updated: 19 August 2026 at 13:36BST

Welcome to the testing guide for the **pRD**. This document outlines how we test new updates, bug fixes, and features to ensure everything runs smoothly before going live. Firstly, We'd like to thank you for your time and help in contributing to pRD!

As with all of pRD's Howto articles and other documentation, if you consider that something is confusing or missing, please check for an existing [issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues), if your issue is not already covered, please [raise a new issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues) by selecting the Documentation Option and we'll do our best to resolve it.

---

## 1. Before You Test (Prerequisites)
* **Environment:** Please make sure that you are testing on the correct staging or local URL - this is particularly important if you are doing install-related testing.

* **Access:** Please ensure you are logged in with the correct user role (e.g., Administrator vs. User vs. Custom Role) depending on what you are testing and please ensure that you test each issue against both built-in roles and custom roles that you create on-the-fly.

* **Check the Issue:** Please carefully read the GitHub Issue concerned to understand what specific fix or feature is being evaluated.

* **Raise an Issue:** If you spot an issue and you wish to fix it at the same time, please register it as an issue before creating a PR with additional/replacement code. Please then link your fix branch to the Issue Number.

---

## 2. Standard Testing Checklist
When you are ready to test a ticket, please run through these standard steps:

- [ ] **Functional Test:** Does the feature or fix do what it is supposed to do? 
- [ ] **Edge Cases:** What happens if you leave fields blank, enter invalid data, or try to break it?
- [ ] **UI / Visual Check:** Does it look correct on both desktop and mobile? (Check for overlapping text or misaligned buttons).
- [ ] **Permissions Check:** If a standard user should be able to access this, can they? Or, if it is supposed to be restricted, is it properly restricted?

---

## 3. How to Report Back
Once you have finished testing an issue, please update the checklist at the top of the GitHub Issue:

1. Please go to the relevant **Bug, Documentation, Feature or Extended Feature or Language Issue**.

2. Please leave a comment and check off the **next** relevant step/status, for example, in the case of **Bugs** please choose Test[s] Failed or Test[s] Passed:


 - [x] **Fix/Code:** _(action allocated to)_ [@greenlanegreb]
 - [x] **Test/Verify:** _(action allocated to)_ [@you] <--- This is what you've just finished
 - [ ] **Test[s] Failed:** _(action allocated to)_ [@greenlanegreb] **OR**
 - [ ] **Test[s] Passed** _(action allocated to)_ [@greenlanegreb]



3. **If your test[s] pass[es]:** Please check the `Test Passed` box by putting in an X into the []. Please **also** add the black `test-status: passed` Label and Remove the black `test-status: on-test` Label.

4. **If your test[s] fail[s]:** Please check the `Test Failed` box, please leave a comment detailing what went wrong and/or (or attach a screenshot). Please **also** add the black `test-status: test-failed` Label and remove the black `test-status: on-test` Label.

5. If you get an(y) error/s please include any relevant log entry from `/logs/error_structured.log` and, if there is any additional information available from the

`Admin -> Site Settings -> Error Log tab` 

whilst searching for any unique error ID provided, please include that too.

---

Taking these steps greatly helps us with fixing issues. Thank you again for your assistance.

---

