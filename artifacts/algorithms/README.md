
# Algorithms and Data Structures

**CS 499 – Enhancement Two**

**Artifact:** CS 360 Inventory Tracker  
**Hector Cortez**

This enhancement adds inventory searching, location filtering, and low-stock sorting.

The application was tested on a Pixel 5 emulator, and all four algorithm unit tests passed.

---

## CS 499 – Milestone Three
### Enhancement Two: Algorithms and Data Structures

### Artifact Description and Selection

I created Inventory Tracker in August 2026 for CS 360: Mobile Architecture and Programming. It is a Java Android app that uses SQLite to store item names, quantities, and locations.

I chose it because the original alphabetical list was fine for a few items, but it made workers scan the screen to find stock in a particular location or see what was running low. In a maintenance storeroom, knowing which parts are low can be more useful than seeing their names in alphabetical order.

### Algorithms and Data Structures

The enhanced app loads the inventory into an ArrayList of InventoryItem objects. Users can search by part of an item name, optionally match a storage location, and sort the results from lowest to highest quantity.

The filter ignores capitalization and surrounding spaces. When quantities are equal, the comparator uses the item name and then the item ID so the order is predictable. Leaving the sort off preserves the order from the database.

Filtering first means the algorithm scans the list once and only sorts the matching items. With n inventory items and m matches, the scan examines n records and the optional sort takes up to O(m log m) comparisons.

In standalone Java checks, inventories of 100, 1,000, and 10,000 records produced the same results as a sort-first baseline. With 10% of the rows matching, the enhanced approach sent 10, 100, and 1,000 rows to the sort, instead of sorting each full inventory.

These were comparisons of input size, not elapsed-time tests. The app still loads all rows from SQLite, so this change does not reduce database reads.

### Course Outcomes

This enhancement demonstrates progress toward Outcomes 3 and 4, as planned in Module One.

For Outcome 3, I used a list and a comparator, evaluated the effect of filtering before sorting, and checked edge cases such as equal quantities and empty results.

For Outcome 4, I applied those choices to a practical stockroom task while keeping the search logic separate from the Android screen.

My overall outcome plan is unchanged. Inventory movement history and schema upgrades are covered by the separate database enhancement.

### Reflection and Next Steps

Working on this enhancement helped me understand how the order of operations can affect the efficiency of an algorithm.

The original application displayed inventory in a basic list. Adding search, location filtering, and quantity sorting made the information more useful for someone who needs to find parts quickly or identify low-stock items.

I learned that filtering results before sorting can reduce the amount of work needed, especially when only a small portion of the inventory matches the search criteria. I also learned the importance of handling equal quantities and empty results so that the application behaves consistently.

I tested the enhanced application using the Pixel 5 emulator and verified its inventory search, filtering, and sorting functionality. All four algorithm unit tests passed.

This enhancement strengthened my understanding of applying algorithms and data structures to a practical software problem.

### Files Included

- **Original_InventoryTracker/** – Original CS 360 Android source project.
- **Enhanced_InventoryTracker/** – Enhanced Android application with searching, location filtering, and low-stock sorting.
- **Milestone Three Narrative** – Word document explaining the enhancement, skills demonstrated, course outcomes, and reflection.
