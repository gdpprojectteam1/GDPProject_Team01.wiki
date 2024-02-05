# **Functional Requirements for Food Bank Management System.**

### **User Registration and Profiles:**

*  The system **MUST** provide a registration form that includes fields for username, password, email address, and role selection.
* User input for email addresses **MUST** be validated for correct format.
*  Passwords **MUST** adhere to a defined strength policy.
* Administrators **MUST** have access to view and manage user profiles for monitoring and support purposes.

### **Donation Management:**

* Donors **MUST** register on the platform using a registration form with fields for username, password, email address, and organization details.
* Users **MUST NOT** have the ability to delete donor profiles without appropriate administrative permissions to prevent data loss.
* The system **MUST NOT** store donor passwords in plain text.
* Donors **MUST** have access to a donation entry form that includes fields for quantity, type of items, and expiration dates.
* Upon successful donation entry, the system **SHALL** automatically generate a donation receipt containing details such as donor information, item details, quantity, and date of donation.
* Users **MUST NOT** have the ability to tamper with the content or format of automatically generated donation receipts.

### **Inventory Management:**

* The system **MUST** have a centralized database to store and manage food inventory data in real-time.
* The system **SHALL** support a labeling system for efficient organization, allowing users to assign labels or tags to items.
* The system **MUST** generate automatic alerts when the quantity of a specific item falls below a predefined threshold, indicating low stock levels.
* Users **MUST NOT** have the ability to directly modify the database structure to maintain data integrity.
* Unauthorized users **MUST NOT** access or attempt to alter the centralized database.
* Users **MUST NOT** be able to delete predefined system-wide categories to prevent unintentional data loss or inconsistency in categorization.
* Users **MUST NOT** have the capability to override or suppress critical alerts without proper authorization.
