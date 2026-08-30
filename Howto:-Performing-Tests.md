# PRD Testing Guide & Instructions
(Document Last Updated: 26 August 2026 at 14:30BST)

Welcome to the testing guide for the **pRD**. This document outlines how we test new updates, bug fixes, and features to ensure everything runs smoothly before going live. Firstly, We'd like to thank you for your time and help in contributing to pRD!

As with all of pRD's Howto articles and other documentation, if you consider that something is confusing or missing, please check for an existing [issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues), if your issue is not already covered, please [raise a new issue](https://github.com/greenlanegreb/parishrecordsdatabase/issues) by selecting the Documentation Option and we'll do our best to resolve it.

_Other resources: [Please Check out our Essential Linux Commands HowTo](https://github.com/greenlanegreb/parishrecordsdatabase/wiki/Howto:-Essential-Linux-Terminal-Commands)._

---

## 1. Before You Test (Prerequisites)
* **Environment:** Please make sure that you are testing on the correct staging or local URL - this is particularly important if you are doing install-related testing. We've added a new section (immediately below this one) for how to create a copy of a live pRD instance and make that second copy into a test copy for new install testing. This will hopefully prove useful for those with limited resources available for testing.

* **Access:** Please ensure you are logged in with the correct user role (e.g., Administrator vs. Data Entry User vs. Custom Role) depending on what you are testing and please ensure that you test each issue against both built-in roles and custom roles that you create on-the-fly.

* **Check the Issue:** Please carefully read the GitHub Issue concerned to understand what specific fix or feature is being evaluated.

* **Raise an Issue:** If you spot an issue and you wish to fix it at the same time, please register it as an issue before creating a PR with additional/replacement code. Please then link your fix branch to the Issue Number.

---

## 2. How to make a live pRD instance into a test copy for new install testing

_This section is only relevant if you are testing the installer. You will need a separate MySQL/MariaDB database at the ready. Please ensure that you use coalition UTF8MB4_

1. please `cp -r` (copy recursive(ly)) your main pRD instance into a test directory - the name of that test directory is wholly your choice and pRD is designed so it can be installed where you like so it doesn't matter how deep you install it or whether you install it in your top level website hosting directory. We'll call the newly copied directory the "test install". You should **not** be deleting any files out of your main pRD instance for this exercise.

2. In your **test install** (the new copied one) - please delete (rm) `config.local.php` (the installer will rewrite this for you correctly).

3. In your **test install** (the new copied one) - Please delete (rm) `INSTALL_LOCK` from your [testcopydirectory]/db directory (this file stops the installer running twice by accident and the Installer will write a new one for you!).  

4. You should then be able to run [testcopydirectory]/testinstall/install (please replace `testcopydirectory` with whatever you called your testcopydirectory). 

Please Note: there is a `CONTRIBUTING.md` and a `README.md` in the code repo for further info but please don't attempt to clone a second install from GitHub - it gets messy and complicated if you're working in the same  website hosting user account:-)

---
## 3. Standard Testing Checklist
When you are ready to test a ticket, please run through these standard steps:

- [ ] **Functional Test:** Does the feature or fix do what it is supposed to do? 
- [ ] **Edge Cases:** What happens if you leave fields blank, enter invalid data, or try to break it?
- [ ] **UI / Visual Check:** Does it look correct on both desktop and mobile? (Check for overlapping text or misaligned buttons).
- [ ] **Permissions Check:** In addition to the Administrative User being able to access and use the functionality, if a standard user should be able to access the functionality, can they? Can a Custom Role you've created do it too? Or, if the functionality is supposed to be restricted, is it properly restricted per role?

_Other resources: [Please Check out our pRD Roles and Permissions HowTo](https://github.com/greenlanegreb/parishrecordsdatabase/wiki/Howto:-pRD-Roles-and-Permissions)._

---

## 4. How to Report Back
Once you have finished testing an issue, please update the checklist at the top of the GitHub Issue:

1. Please go to the relevant **Bug, Documentation, Feature or Extended Feature or Language Issue**.

2. Please leave a comment and check off the **next** relevant step/status, for example, in the case of **Bugs** please choose Test[s] Failed or Test[s] Passed:


 - [x] **Fix/Code:** _(action allocated to)_ [@greenlanegreb]
 - [x] **Test/Verify:** _(action allocated to)_ [@you] <--- This is what you've just finished
 - [ ] **Test[s] Failed:** _(action allocated to)_ [@greenlanegreb] **OR**
 - [ ] **Test[s] Passed** _(action allocated to)_ [@greenlanegreb]

_Please Note: Please don't remove previous ticks. These give us a historical quick view of the issue history!_

3. **If your test[s] pass[es]:** Please check the `Test Passed` box by putting in an X into the []. Please **also** add the black `test-status: passed` Label and Remove the black `test-status: on-test` Label.

4. **If your test[s] fail[s]:** Please check the `Test Failed` box, please leave a comment detailing what went wrong and/or (or attach a screenshot). Please **also** add the black `test-status: failed` Label and remove the black `test-status: on-test` Label.

5. If you get an(y) error/s please include any relevant log entry from `/logs/error_structured.log` and, if there is any additional information available from the

`Admin -> Site Settings -> Error Log tab` 

whilst searching for any unique error ID provided, please include that too.

---

Taking these steps greatly helps us with fixing issues. Thank you again for your assistance.

---

