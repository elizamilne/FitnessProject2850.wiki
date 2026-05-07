# Unit Testing

## Overview

Unit testing was used throughout development to test individual parts of the application separately. This helped make sure that functions and features worked correctly before being integrated into the full system.

The main aim of unit testing was to:
- reduce bugs
- check validation worked correctly
- make development more reliable
- identify problems early

---

# Areas Tested

The following parts of the system were unit tested:
- user registration
- login validation
- workout creation
- statistics calculations
- form validation

---

# Example Unit Tests

## User Registration Tests

| Test | Expected Result | Result |
|---|---|---|
| Valid account details entered | Account created successfully | Pass |
| Empty username field | Error message displayed | Pass |
| Invalid email entered | Error message displayed | Pass |
| Password too short | Validation prevents submission | Pass |

---

## Login Tests

| Test | Expected Result | Result |
|---|---|---|
| Correct login details | User logged in | Pass |
| Incorrect password | Error message displayed | Pass |
| Empty login fields | Validation message displayed | Pass |

---

## Workout Logging Tests

| Test | Expected Result | Result |
|---|---|---|
| Valid workout added | Workout saved successfully | Pass |
| Empty workout fields | Error message displayed | Pass |
| Invalid distance value | Validation prevents submission | Pass |
| Negative duration entered | Validation prevents submission | Pass |

---

## Statistics Tests

| Test | Expected Result | Result |
|---|---|---|
| Total distance calculation | Correct value displayed | Pass |
| Average pace calculation | Correct value displayed | Pass |
| Empty statistics data | Default values displayed | Pass |

---

# Validation Testing

Validation testing was important to make sure users could not enter invalid data into the system.

Examples of validation tested:
- empty form fields
- invalid email formats
- negative numbers
- incorrect password lengths

---

# Problems Found During Testing

| Problem | Fix Applied |
|---|---|
| Workout data not saving correctly | Updated validation checks |
| Incorrect average pace calculation | Fixed calculation formula |
| Login accepted empty fields | Added required field validation |

---

# Testing Tools

Tools used during testing:
- JUnit
- Manual testing
- Browser testing tools

---

# Conclusion

Unit testing helped identify problems early during development and improved the reliability of the application. Testing individual features separately made it easier to debug issues and ensure that validation and calculations worked correctly.