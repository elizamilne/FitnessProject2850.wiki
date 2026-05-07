# Integration Testing

## Overview

Integration testing was carried out to make sure different parts of the application worked together correctly. While unit testing focused on individual functions, integration testing checked how the frontend, backend, and database interacted as a complete system.

---

# Areas Tested

The following integrations were tested:
- frontend and backend communication
- backend and database connection
- user authentication
- workout data storage
- statistics retrieval

---

# User Authentication Testing

| Test | Expected Result | Result |
|---|---|---|
| User logs in with correct details | User is taken to dashboard | Pass |
| Incorrect login details entered | Error message displayed | Pass |
| User logs out | Session ends | Pass |

---

# Workout Logging Integration

| Test | Expected Result | Result |
|---|---|---|
| Workout displayed on dashboard | Newly added workout visible | Pass |
| Invalid workout data submitted | Validation error displayed | Pass |

---

# Statistics Integration

| Test | Expected Result | Result |
|---|---|---|
| Workout added | Statistics update automatically | Pass |
| Multiple workouts added | Correct totals displayed | Pass |
| No workout data available | Empty statistics board shown correctly | Pass |

---

# Database Integration Testing

| Test | Expected Result | Result |
|---|---|---|
| User account created | User information saved | Pass |
| Workout deleted | Workout removed from database | Pass |
| User updates profile | Changes stored correctly | Pass |

---

# Problems Found

| Problem | Solution |
|---|---|
| Workout data not appearing immediately | Refreshed frontend state after submission |
| Login session not saving | Updated authentication handling |

---


