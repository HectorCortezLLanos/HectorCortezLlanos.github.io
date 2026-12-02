
# Algorithms and Data Structures

CS 499 - Enhancement Two

Artifact: CS 360 Inventory Tracker

This enhancement adds inventory searching, location filtering, and low-stock sorting.

The application was tested on a Pixel 5 emulator, and all four algorithm unit tests passed.
CS 499 - Milestone Three
Enhancement Two: Algorithms and Data Structures
Hector Cortez
Artifact Description and Selection
I created Inventory Tracker in August 2026 for CS 360: Mobile Architecture and Programming. It is a Java Android app that uses SQLite to store item names, quantities, and locations. I chose it because the original alphabetical list was fine for a few items, but it made workers scan the screen to find stock in a particular location or see what was running low. In a maintenance storeroom, knowing which parts are low can be more useful than seeing their names in alphabetical order.
Algorithms and Data Structures
The enhanced app loads the inventory into an ArrayList of InventoryItem objects. Users can search by part of an item name, optionally match a storage location, and sort the results from lowest to highest quantity. The filter ignores capitalization and surrounding spaces. When quantities are equal, the comparator uses the item name and then the item ID so the order is predictable. Leaving the sort off preserves the order from the database.
Filtering first means the algorithm scans the list once and only sorts the matching items. With n inventory items and m matches, the scan examines n records and the optional sort takes up to O(m log m) comparisons. In standalone Java checks, inventories of 100, 1,000, and 10,000 records produced the same results as a sort-first baseline. With 10% of the rows matching, the enhanced approach sent 10, 100, and 1,000 rows to the sort, instead of sorting each full inventory. These were comparisons of input size, not elapsed-time tests. The app still loads all rows from SQLite, so this change does not reduce database reads.
Course Outcomes
This enhancement demonstrates progress toward Outcomes 3 and 4, as planned in Module One. For Outcome 3, I used a list and a comparator, evaluated the effect of filtering before sorting, and checked edge cases such as equal quantities and empty results. For Outcome 4, I applied those choices to a practical stockroom task while keeping the search logic separate from the Android screen. My overall outcome plan is unchanged. Inventory movement history and schema upgrades are still reserved for the database milestone.
Reflection and Next Steps
The main challenge was adding database features without affecting the inventory functions I had already tested. I learned that a quantity change should also leave a record so users can see what happened later. Keeping the quantity update and history entry in one transaction helps prevent incomplete records. I ran the enhanced app on the Pixel 5 emulator and checked that existing inventory was still available. I added items, changed quantities, viewed the stock history, and confirmed that deletions were recorded. After stopping and restarting the app, the inventory and history were still saved. All six manual checks passed. I also ran DatabaseHistoryTest in Android Studio, and both Android tests passed: one checked recording adjustments and deletions, and the other checked upgrading an older database without erasing existing records. The Gradle build was successful. I will review instructor feedback and make any final improvements before publishing the project in my ePortfolio.
Files Included
Original_InventoryTracker/ – original CS 360 Android project.
Enhanced_InventoryTracker/ – cumulative Android project through the database enhancement, with README and Android database tests.
Changed: DatabaseHelper.java, InventoryService.java, MainActivity.java, activity_inventory.xml.
New test: DatabaseHistoryTest.java (Android instrumented tests).


