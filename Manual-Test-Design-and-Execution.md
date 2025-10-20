**Task:** Create a spreadsheet or document containing five test cases for the selected flow. Each test case should include the following fields:
| Field | Description |
|--------|--------------|
| **Test ID** | Unique identifier for the test case |
| **Description** | Brief summary of the test objective |
| **Preconditions** | Setup or requirements before test execution |
| **Test Steps** | Step-by-step actions to perform |
| **Expected Result** | What should happen if the system behaves correctly |
| **Status** | Passed / Failed |
| **Evidence** | Screenshots, logs, or observations (if applicable) |

# TC001: Add product to the cart 
**Description:** This test case aims to validate if the user can add a product to the cart
**Pre conditions:**
* User has access to the site

**Steps**

Step | Scenario | Expected   result
-- | -- | --
1 | Navigate to https://practicesoftwaretesting.com/ | The ToolShop Demo page is loaded correctly<br>"TOOLSHOP Demo" logo is displayed on the top left corner<br>A Toolshop image is shown as a header<br><br>Below, the site is divided into 2 areas:<br>* Left column with sorting and filtering options<br>* Right with a grid view for available tools.<br>The grid view displays an image of the product, its name, and price.
2 | From the product grid, click on any available product | The user is redirected to the PDP (Product Description Page) and all relevant information about the product is displayed. Below the product's description, there is the quantity selector and buttons "Add to cart" and "Add to favorites"
3 | Select the desired quantity in the quantity selector and click the "Add to cart" button | A green toast is displayed in the upper right corner, stating that the product was added to the cart<br>The cart icon is updated with the correct amount of items that were added
4 | Navigate to the cart page | The cart page loads correctly.<br>All the products added to the cart are displayed in the correct quantity<br>The prices for each product are calculated and displayed correctly<br>The overall total price is calculated correctly

**Status:** ✅**PASSED**

**Evidence**
[![Alt Text](https://github.com/user-attachments/assets/c388d489-31f0-4154-9e3a-dd685f50551c)](https://github.com/user-attachments/assets/c388d489-31f0-4154-9e3a-dd685f50551c)

[![Alt Text](https://github.com/user-attachments/assets/2bd795af-2496-4fff-938b-5cadc1b8e6fe)](https://github.com/user-attachments/assets/2bd795af-2496-4fff-938b-5cadc1b8e6fe)



# TC002: Cart Page - proceed to checkout (Sign in during checkout)
**Description:** This test case aims to verify if the user can login during the checkout process and place the order successfully.

**Pre conditions:**
* User is on https://practicesoftwaretesting.com/ 
* User is NOT logged in
* There is at least one product added to the cart

**Steps**
Step | Scenario | Expected   result
-- | -- | --
1 | Click on the cart icon | The cart page loads correctly.<br>All the products added to the cart are displayed in the correct quantity.<br>The prices for each product are calculated and displayed correctly.<br>The overall total price is calculated correctly
2 | Click the "Proceed to checkout" button | The user is redirected to the Login page<br>There are 2 options available:<br> 1. Login as an existing user (or either create a new account)<br>2. Continue as a guest
3 | Fill in valid matching Email and Password information<br>Click Login<br><br>email: customer2@practicesoftwaretesting.com<br>password: welcome01 | The user is logged in successfully and can proceed to the Billing information<br><br>"Hello _name_, you are already logged in. You can proceed to checkout." message is displayed.
4 | Click the "Proceed to checkout" button | The Billing Address section is displayed with the following required fields:<br>Your Street<br>Your City<br>State<br>Your Country<br>Your Postcode<br><br>Greyed out "Proceed to checkout" button
5 | Fill in all required fields with valid information and click the "Proceed to checkout" button | Payment information section is displayed with a dropdown for payment information selection<br>Greyed out "Confirm" button
6 | Choose %payment_method% as the payment method from the dropdown menu | Required fields for the selected payment method are displayed
7 | Fill in all mandatory information for the selected payment method and click "Confirm" | A green confirmation message is displayed informing that the payment was successful
8 | Click the "Confirm" button | The user is redirected to the order confirmation page<br>The following message is displayed<br>Thanks for your order! Your invoice number is _order number_.
9 | Click the user's name on the upper right corner and select the "My invoices" option from the menu | The Invoices page is displayed with all the purchases made by the user.<br>The purchase list is shown as a table and is sorted by date, in descending order, meaning that the most recent order is displayed first.<br>The Invoices table has the following columns:<br>Invoice Number<br>Billing Address<br>Invoice Date<br>Total<br>Details button<br><br>The order just placed is the first on the list.
10 | Click on the "Details" button for the order just placed (the first item in the list) | The Invoice Details page is displayed with details about the invoice<br>There is a Download PDF button<br>General information (such as Invoice Number, Invoice Date, and Total)<br>Payment Information (Payment Method, Gift Card Number, Validation Code)<br>Billing Address (Street, Postal code, City, State, and Country)<br>Products (Quantity, Product, Price, and Total)<br><br>All the information about products, quantities, and prices displayed in the order details page match the order just placed.

**Status:** ❌**FAILED** on Step 9 (The recent order is not in the invoice list)

**Evidence**<br>
a) Payment method choice (Step 7)
[![Alt Text](https://github.com/user-attachments/assets/64c74c41-5a14-48da-8284-818ad9f64600)](https://github.com/user-attachments/assets/64c74c41-5a14-48da-8284-818ad9f64600)

b) Order confirmation (Step 8)
[![Alt Text](https://github.com/user-attachments/assets/64ff43c8-a326-4eb1-95b5-ba5154fbd3aa)](https://github.com/user-attachments/assets/64ff43c8-a326-4eb1-95b5-ba5154fbd3aa)

c) Invoices list (Step 9) – FAILED – it is empty (the order just placed is not displayed)
[![Alt Text](https://github.com/user-attachments/assets/868ee0b0-e065-454a-b927-8d66b74e43df)](https://github.com/user-attachments/assets/868ee0b0-e065-454a-b927-8d66b74e43df)


## TC003: Cart Page - proceed to checkout as a guest
**Description:** This test case aims to verify if the user can complete the checkout process without signing in (as a guest).

**Pre conditions:**
* User is on https://practicesoftwaretesting.com/ 
* User is NOT logged in
* There is at least one product added to the cart


**Steps**
Step | Scenario | Expected   result
-- | -- | --
1 | Click on the cart icon | The cart page loads correctly.<br>All the products added to the cart are displayed in the correct quantity.<br>The prices for each product are calculated and displayed correctly.<br>The overall total price is calculated correctly.
2 | Click the "Proceed to checkout" button | The user is redirected to the Login page<br>There are 2 options available:<br>1. Login as an existing user (or either create a new account)<br>2. Continue as a guest
3 | Select the "Continue as Guest" tab | A form for guest checkout is displayed.<br>The following mandatory information is requested:<br>Email address<br>First Name<br>Last Name<br><br>Greyed out "Continue as Guest" button
4 | Fill in all mandatory fields with valid information<br>Click the "Continue as Guest" button | The message "Continuing as guest: _first name_ _last name_ (_email_)" is displayed<br>The button "Proceed to checkout"
5 | Click the "Proceed to checkout" button | The Billing Address section is displayed with the following required fields:<br>Your Street<br>Your City<br>State<br>Your Country<br>Your Postcode<br><br>greyed out "Proceed to checkout" button
6 | Fill in all required fields with valid information and click the "Proceed to checkout" button | Payment information section is displayed with a dropdown for payment information selection<br>Greyed out "Confirm" button
7 | Choose %payment_method% as payment method from the dropdown menu | Required fields for the selected payment method are displayed
8 | Fill in all mandatory information for the selected payment method and click "Confirm" | A green confirmation message is displayed informing that the payment was successful
9 | Click the "Confirm" button | The user is redirected to the order confirmation page<br>The following message is displayed<br><br>Thanks for your order! Your invoice number is <order number>.

**Status:** ✅**PASSED**

**Evidence**
a) Continuing as a guest (Step 4)
[![Alt Text](https://github.com/user-attachments/assets/76f85ece-8a08-4065-b336-5db08452a7c9)](https://github.com/user-attachments/assets/76f85ece-8a08-4065-b336-5db08452a7c9)

b) Payment confirmation (Step 8)
[![Alt Text](https://github.com/user-attachments/assets/3ab06be7-318b-4fd3-887f-ea238db00f78)](https://github.com/user-attachments/assets/3ab06be7-318b-4fd3-887f-ea238db00f78)

c) Order confirmation (Step 9)
[![Alt Text](https://github.com/user-attachments/assets/889ae675-601e-4161-a713-c6b133a804a4)](https://github.com/user-attachments/assets/889ae675-601e-4161-a713-c6b133a804a4)


## TC004: Update product quantity in the cart
**Description:** The objective of this test case is to verify that the user can update the quantity of a product in the cart.

**Pre conditions:**
* User is on https://practicesoftwaretesting.com/ 
* There is at least one product added to the cart

* User has access to the site
**Steps**

Step | Scenario | Expected   result
-- | -- | --
1 | Click on the cart icon | The cart page loads correctly.<br>All the products added to the cart are displayed in the correct quantity.<br>The prices for each product are calculated and displayed correctly.<br>The overall total price is calculated correctly.
2 | Type "-1" on the quantity field of any of the items in the cart and click anywhere outside the text box | The system does not allow the input of the "-" sign, and the quantity is changed to 1.<br>If the previous quantity was greater than 1, a toast message is displayed on the upper-right corner of the screen stating that the product quantity was updated.<br>The total price for the item is updated and reflects the unit price of the product.
3 | Type "0" on the quantity field of any of the items in the cart and click anywhere outside the text box | The system does not allow the input of the number "0"; therefore, the quantity is automatically changed to 1.<br>If the previous quantity was greater than 1, a toast message is displayed on the upper-right corner of the screen stating that the product quantity was updated.<br>The total price for the item is updated and reflects the unit price of the product.
4 | Type any number greater than 1 in the quantity field and click anywhere outside the text box | A toast message is displayed on the upper-right corner of the screen stating that the product quantity was updated.<br>The total price for the product is updated and reflects the unit price * the informed quantity.

**Status:** ✅**PASSED**
**Evidence**
[![Alt Text](https://github.com/user-attachments/assets/746a00d7-36a3-49b1-8742-c1f04f90fa56)](https://github.com/user-attachments/assets/746a00d7-36a3-49b1-8742-c1f04f90fa56)

## TC005: Navigate back to catalog from the cart page
**Description:** This test case aims to verify that the user can go back to the catalog by clicking the "Continue Shopping button"

**Pre conditions:**
* User is on https://practicesoftwaretesting.com/ 
* There is at least one product added to the cart

**Steps**

Step | Scenario | Expected   result
-- | -- | --
1 | Click on the cart icon | The cart page loads correctly.<br>All the products added to the cart are displayed in the correct quantity.<br>The prices for each product are calculated and displayed correctly.<br>The overall total price is calculated correctly.
2 | Click the "Continue Shopping" button | The user is redirected back to the home page.<br>The product catalog is displayed.<br>The cart icon on the upper right portion of the screen displays the correct number of items added to the cart.

**Status:** ✅**PASSED**

**Evidence**
[![Alt Text](https://github.com/user-attachments/assets/3d0ae7d8-04bb-46ca-a5f4-dddd7b60a5f2)](https://github.com/user-attachments/assets/3d0ae7d8-04bb-46ca-a5f4-dddd7b60a5f2)
[Video recording](https://app.screencast.com/cBmKkzF7BDsF1)