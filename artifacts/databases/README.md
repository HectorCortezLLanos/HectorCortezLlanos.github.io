
# Databases

CS 499 - Enhancement Three

Artifact: CS 360 Inventory Tracker

This enhancement adds inventory movement history, SQLite transactions, and database upgrades that preserve existing records.

The enhanced application was tested on a Pixel 5 emulator. All six manual checks and both Android database tests passed.

# Databases

**CS 499 – Enhancement Three**

**Artifact:** CS 360 Inventory Tracker  
**Hector Cortez**

This enhancement adds inventory movement history, SQLite transactions, and database upgrades that preserve existing records.

The enhanced application was tested on a Pixel 5 emulator. All six manual checks and both Android database tests passed.

---

## CS 499 – Milestone Four
### Enhancement Three: Databases

### Artifact Description and Selection

I developed Inventory Tracker in August 2026 while taking CS 360: Mobile Architecture and Programming. The project is an Android app built with Java, XML, and SQLite. I selected it for my ePortfolio because it gives me an opportunity to show how I can improve an application I previously developed. Users can create accounts, manage inventory items, and update quantities. However, the original version did not track previous stock adjustments, making it difficult to review what had changed. I also noticed that updating the database version could remove stored information, which was another problem I wanted to address.

### Database Enhancement

I raised the database version from 1 to 2 and added an inventory_movements table. Each new entry stores the item ID and name, the quantity change, the quantity after the operation, a short action label, and a timestamp. The app records additions, adjustments, and deletions, and the new View Stock History button shows recent changes. History is retained after an item is deleted. I also added an index for looking up an item’s history by time.

### Protecting Existing Data

One problem I found in DatabaseHelper was how the app handled database upgrades. Instead of keeping the saved information, the old method removed the user and inventory tables and created them again. I changed this so the application can add the movement history table without deleting existing accounts or inventory records. I also grouped quantity updates and history records into a single SQLite transaction. If either operation fails, the database can roll back the changes instead of saving incomplete information. The existing inventory is preserved, but older adjustments cannot be recovered because the original application never recorded them.

### Skills and Course Outcomes

This work demonstrates SQLite table design, versioned schema migration, indexed queries, transactions, and connecting database records to an Android screen. It supports Outcome 3 through evaluating how records are stored and accessed, Outcome 4 through implementing useful database functionality, and Outcome 5 through reducing the risk of lost or inconsistent data. My overall course-outcome plan has not changed. The earlier software engineering and algorithms improvements remain part of the same cumulative project.

### Reflection and Next Steps

The main challenge was adding database features without affecting the inventory functions I had already tested. I learned that a quantity change should also leave a record so users can see what happened later. Keeping the quantity update and history entry in one transaction helps prevent incomplete records. I ran the enhanced app on the Pixel 5 emulator and checked that existing inventory was still available. I added items, changed quantities, viewed the stock history, and confirmed that deletions were recorded. After stopping and restarting the app, the inventory and history were still saved. All six manual checks passed. I also ran DatabaseHistoryTest in Android Studio, and both Android tests passed: one checked recording adjustments and deletions, and the other checked upgrading an older database without erasing existing records. The Gradle build was successful. I will review instructor feedback and make any final improvements before publishing the project in my ePortfolio.

### Files Included

- **Original_InventoryTracker/** – original CS 360 Android project.
- **Enhanced_InventoryTracker/** – cumulative Android project through the database enhancement, with README and Android database tests.
- **Changed:** DatabaseHelper.java, InventoryService.java, MainActivity.java, activity_inventory.xml.
- **New test:** DatabaseHistoryTest.java (Android instrumented tests).
