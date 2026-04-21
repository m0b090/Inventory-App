App Overview:

This app was built as a simple warehouse inventory management tool. The goal was to allow users to track items, update quantities, and keep up with where things are located. It also includes a basic SMS alert feature for low inventory. The main need it addresses is keeping inventory organized in a way that is quick, straightforward, and doesn’t require a complicated system.

UI Design and Features:

The app includes a login screen, a main inventory screen, and an add/edit item screen. The main screen uses a grid layout to show only key information like quantity and location, which helps avoid clutter. From there, users can add items or open an existing one to edit more detailed information. The layout was kept simple and focused so it’s easy to navigate without overwhelming the user. Separating the views instead of putting everything on one screen made the app feel more intuitive.

Development Approach:

The development process was handled in an iterative way, focusing on one piece at a time. Core functionality like the database was set up first, then connected to the UI afterward. When issues came up, especially with things like SMS permissions, outside resources like Stack Overflow were used to troubleshoot and move forward. That process of researching and testing different solutions ended up being a big part of getting everything working correctly.

Testing Process:

Testing was done mainly using the Android emulator, running the app frequently after making changes. This helped confirm that features like adding, updating, and deleting items were working as expected. It also made it easier to catch UI issues like spacing, layout problems, and button behavior that weren’t obvious at first. Regular testing made sure small issues didn’t turn into bigger ones later.

Challenges and Problem Solving:

One of the bigger challenges was getting the SMS feature working correctly, especially handling user permissions. That required some trial and error along with digging through documentation and forums. Another challenge was structuring the app so the main screen stayed clean while still allowing more detailed item information when needed. This was solved by separating the overview screen from the item detail view and being intentional about what information is shown in each place.

Areas of Strength:

The strongest part of the app is the core database functionality. Creating, reading, updating, and deleting items works consistently, which is the foundation of the app. Getting that working alongside the UI helped turn the project into a functional application rather than just a collection of separate features.
