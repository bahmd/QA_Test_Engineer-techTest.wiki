# System selection and understanding
**Task:** Select a publicly accessible system and describe one critical functional flow (e.g., placing an order, user login, registration, checkout, etc.).

**Expected Output:**<br>
1. Provide a detailed description of the selected flow and explain the reasoning behind your choice.
2. Identify the main test scenarios, including both positive and negative cases.
3. Highlight any potential risks or dependencies (e.g., login required, unstable APIs, captcha validation, etc.).

## Chosen system
Toolshop Demo - https://practicesoftwaretesting.com/

Git code and documentation - https://github.com/testsmith-io/practice-software-testing

This is a demo e-commerce platform for tools, specially designed for QA practicing. It includes e-commerce features such as product catalog, cart, checkout, and user authentication. It also separates users into 2 tiers: regular users and administrators.

## Critical functional flow chosen: Product purchase (including checkout)
The checkout flow (from navigating to the site, adding searching for a product, adding it to the cart, logging in and checking out) was chosen because it is one of the most critical flows in any e-commerce application. Also, because it involves multiple components and integrations, such as catalog, cart, authentication, and payment. This is ideal for testing functionality, UI, and process consistency. Besides that, it allows the evaluation of user experience, error handling, and data validation.

### Flow Description
The flow includes small variations as when the user decides to log in throughout the process. But to summarize it, the flow could be described as:
1. Access the main website https://practicesoftwaretesting.com/
2. From the Toolshop catalog section, select a product and open its details by clicking on its image or title
3. Optional: change quantity
4. Add the product to the cart
5. View the shopping cart
6. Proceed to checkout
7. Login if an existing user / Register if a new user
8. Fill in shipment details
9. Choose payment method and details
10. Confirm the order
11. Verify the success message and order number
Additional steps could include:
12. Navigate to the “My invoices” page 
13. Verify the order is listed as the most recent order
14. Check order details

## Main test scenarios
### Positive Scenarios

**ID** | **Scenario** | **Expected result**
-- | -- | --
**P1** | Log in with valid credentials before adding products to the cart | Login is successful, and the cart is empty (no carts from previous sessions are displayed)
**P2** | Add one product to the cart | Product is added to the cart at the correct price and quantity
**P3** | Log in with valid credentials during the checkout flow (after adding products to the cart) | Login is successful, and the user can continue with the checkout flow (the products already added to the cart are maintained)
**P4** | View the Cart page | The cart page is displayed with correct products and their respective quantity and prices
**P5** | Update product quantity in the cart | The total price is updated correctly according to the new quantity
**P6** | Navigate back to the catalog from the cart page (Continue shopping) | The user is redirected to the home page and can view the catalog again
**P7** | Add another product to the cart | The cart displays all the products added with correct price, quantity, and totals
**P8** | Remove a product from the cart | The product is removed, and the total price is updated correctly
**P9** | Complete checkout as a signed-in user with valid shipping and payment data | The order is completed successfully, and the confirmation message and order number are displayed
**P10** | Complete checkout as a guest with valid shipping and payment information | The order is completed successfully, and the confirmation message and order number are displayed
**P11** | As a signed-in user, verify the Invoice details from the My Invoices page | The user can view the invoice (order details) for the order that was just placed

### Negative Scenarios

**ID** | **Scenario** | **Expected result**
-- | -- | --
**N1** | Attempt to checkout without being signed in | The user is redirected to the sign in page
**N2** | Select to checkout as a guest and leave mandatory “guest” fields empty | Required fields are highlighted, and the user cannot continue with the checkout
**N3** | Leave mandatory fields empty in the Billing Address area | The user cannot proceed to the payment area
**N4** | Do not select a payment method | The user cannot place the order
**N5** | Leave mandatory fields empty in the payment area | The mandatory fields are highlighted, and the user cannot proceed with the checkout
**N6** | Exceed available stock quantity | System displays an error and prevents checkout (currently not implemented on this demo site)
**N7** | Change quantity to 0 or negative numbers | The user is not allowed to change quantity to 0 or negative numbers. The system will replace “0” and “-“ characters with 1
**N8** | Simulate network failure | All data is preserved, and the page is refreshed correctly when the connection is restored

## Risks and Dependecies
* Login required: Some flows (checkout, order history, dashboards, categories/brands/products management, etc.) require authentication. There are 2 types of users available on the platform (regular users and administrators)
* Network / API dependency: If the demo site and environment become unstable, automated tests may fail during a timeout. This may also lead to dynamic time for UI loading
* Dynamic data: Products, stock, or prices may change from one run to another.
* No real payment integration | This site has 100% simulated flows, which means no real transaction occurs. We can only validate confirmation of successful orders.
