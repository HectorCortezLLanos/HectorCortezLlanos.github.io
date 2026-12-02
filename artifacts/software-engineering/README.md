
# Software Engineering and Design

CS 499 - Enhancement One

Artifact: CS 360 Inventory Tracker

This enhancement separates inventory operations from the Android activity, improves input validation, and adds salted password hashing to protect user credentials.

The enhanced application was tested on a Pixel 5 emulator. All five unit tests passed.

---

## CS 499 - Milestone Two
### Enhancement One: Software Design and Engineering

Hector Cortez

### Artifact Description and Selection

The artifact is Inventory Tracker, an Android application I created in August 2026 for CS 360: Mobile Architecture and Programming. It is written in Java with XML layouts and a local SQLite database. The original project provides user registration and login, an inventory table, item creation and deletion, quantity adjustments, and optional SMS notifications when an item reaches zero. I selected it because it is a complete, practical mobile application that can be improved in measurable ways while retaining its existing functions. It demonstrates user-interface programming, database integration, event handling, and the ability to identify maintenance and security problems in an existing codebase.

### Software Engineering Enhancement

For this first enhancement, I separated inventory business operations from the activity by introducing InventoryService. MainActivity remains responsible for screens and user interaction, while the service delegates validated operations to DatabaseHelper. I also introduced InputValidator to reuse consistent checks for usernames, passwords, item fields, and whole-number inventory quantities. Previously, entering a nonnumeric quantity could throw a NumberFormatException; the enhanced code rejects malformed or out-of-range quantities and displays a message instead. The inventory-loading method now closes its Cursor automatically, which reduces the chance of leaking database resources.

The most significant security change is password storage. In the original project, user passwords were inserted into SQLite as plaintext and compared directly in a query. The enhanced version hashes new passwords using PBKDF2-HMAC-SHA256 with a unique random salt and 210,000 iterations, and checks login attempts against the stored hash. An existing account can still log in with its original password; following a successful legacy login, the password is replaced with a hash. This preserves compatibility with existing demonstration data, although dormant legacy accounts remain in the old format until they are accessed. The database schema migration and inventory movement-history features are intentionally reserved for the later database enhancement.

### Skills and Course Outcomes

These changes demonstrate refactoring, separation of concerns, reusable validation, exception-safe input handling, secure credential processing, and the design of testable Java classes. I added unit tests for valid and invalid quantities, required fields, password verification, and randomized salts. This enhancement supports Course Outcome 2 through clear technical communication and code documentation; Outcome 4 through maintainable software design and appropriate development techniques; and Outcome 5 through finding and mitigating a password-storage vulnerability. I have not changed the overall course-outcome coverage plan: the algorithms and database enhancements will provide additional evidence for Outcomes 3, 4, and 5, and the final portfolio will address Outcome 1 through its broader presentation and reflection on collaboration and stakeholder needs.

### Reflection and Next Steps

Working on this enhancement highlighted how an application can perform its main tasks yet still have weaknesses in maintainability, input handling, and security. I learned that moving business rules out of an activity makes the code easier to follow and gives me one place to enforce validation rules. The password change also made me think about how to preserve access for existing users instead of only updating the registration process.

I ran the enhanced app in the Pixel 5 emulator and verified that login, duplicate username handling, and adding, updating, and deleting inventory items worked. All five unit tests passed in Android Studio, covering input validation and password hashing. I did not separately verify that an existing plaintext password was converted to a hash after login. I will incorporate instructor feedback before publishing the final portfolio artifact.

### Files Included

- Original_InventoryTracker/ — untouched original CS 360 source project
- Enhanced_InventoryTracker/ — enhanced Android project and README
- New files: InputValidator.java, InventoryService.java, PasswordHasher.java
- New unit tests: InputValidatorTest.java and PasswordHasherTest.java
