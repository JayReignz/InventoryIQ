# InventoryIQ

InventoryIQ is an Android inventory management application designed to help users track and manage inventory efficiently. The application allows users to create an account, log in securely, add inventory items, update existing items, delete items, and monitor inventory quantities and locations. It also includes optional SMS notifications that can alert users when an item's quantity reaches zero. The primary goal was to create a simple and functional inventory management system that makes it easy for users to keep track of important inventory information.

## User-Centered UI Design

The screens necessary to support the user's needs included a login and account creation screen, an inventory dashboard, and an SMS notification permission screen. The inventory dashboard provides fields for the item name, SKU, quantity, and location, along with controls for adding, editing, and deleting inventory records. I kept the interface simple and organized so users could quickly understand how to interact with the application. I believe these designs were successful because the main inventory functions are accessible from one screen and users can manage their inventory without navigating through unnecessary menus.

## Coding Approach

I approached the coding process by developing and testing the application in smaller sections instead of attempting to implement everything at once. I first established the user interface and navigation and then connected the application to an SQLite database. From there, I implemented account creation and login functionality followed by the CRUD operations needed to create, read, update, and delete inventory records. Finally, I implemented the SMS permission and notification functionality. Breaking development into smaller components made troubleshooting easier and is an approach I can use in future software development projects.

## Testing

I tested InventoryIQ throughout development using the Android Studio emulator. Instead of waiting until the entire application was complete, I tested individual features as they were implemented. This included creating accounts, logging in, adding inventory items, editing quantities, deleting records, logging out, and testing the SMS permission process. Testing was important because it helped identify problems before additional features were added. It also confirmed that information stored in the SQLite database remained available as expected.

## Innovation and Challenges

One area where I had to innovate and overcome challenges was connecting the different parts of the application while maintaining a consistent user experience. The application needed to manage database information, move between multiple screens, handle user input, and request Android permissions without interfering with the core inventory features. Developing these components individually and then integrating them allowed me to solve problems more efficiently. The SMS feature was especially useful for learning how Android permissions interact with application functionality.

## Demonstrating My Knowledge and Skills

I was particularly successful with the inventory management portion of the application. Implementing SQLite database storage along with CRUD functionality demonstrated my ability to connect a mobile user interface to persistent data. Users can add inventory records, view the stored information, edit quantities and other item information, and delete records directly from the inventory dashboard. Bringing these features together into a functional Android application demonstrated the mobile development skills I developed throughout CS-360.
