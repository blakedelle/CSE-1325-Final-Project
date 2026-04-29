# Book Store GUI (Java Swing)

## Overview

A small Java desktop application to browse, search, and purchase books. The GUI uses Swing and reads the catalog from a plain text file.

## Features

- Search by title/author (ex. `John Smith`), exact price (ex. `10.00`, or price range (ex. `10.00-20.00`)

- Add/remove items to a shopping cart

- Checkout with a receipt dialog

## Build and run (command line)

1. Navigate to the project directory and run the GUI:
`java -cp bin BookStoreGUI`

2. Select which type of search to run from the dropdown menu

3. Enter search term in the search text box and click the Search button

4. Click on any item to select it and then click `Add to Cart` to add the selected item to the cart

5. Click `View Cart` to view the cart in a new window

6. In the cart window, click on any item to select it and then click `Remove from Cart` to remove the selected item from the cart

7. Click `Checkout` to empty the cart