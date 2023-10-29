# USE CASE Diagram
![USE CASE DIAGRAM](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/UseCaseD.png)
# EXPANDED USE CASE

## Use Case Name: Product Category Selection 

**Actor:** Customer 

**Scenario:** The customer selects the "Product Categories" option from the online shopping application. The system displays a list of product categories available for browsing and shopping. 

The customer has the option to perform various actions on the product categories: 

1. The customer successfully explores a category, finds products of interest, and may add them to their shopping cart. 

2. The customer selects a product category to explore its contents. They can browse through various subcategories and products within the chosen category. 

3. While exploring a category, the customer can use the search function to find specific products or subcategories within the currently selected category.  

4. Within a product category, the customer can sort products based on criteria like price, popularity, or rating. They can also apply filters to narrow down product options based on attributes like size, color, brand, and more. 

**Exceptions:**

1. If there are technical issues with displaying product categories or retrieving product information, the system should display an error message and provide instructions for the customer to try again later or contact customer support. 

2. If a selected category does not contain any products or subcategories, the system should inform the customer that there are no items available in that category. 

3. If the customer's search query within a category yields no results, the system should display a message indicating that no matching products were found. 

**Preconditions:**

1. The customer has navigated to the "Product Categories" section within the app. 

2. The system has up-to-date product category information.  

**Postconditions:** 

1. After performing actions within the product category section, the customer can proceed to add selected items to their shopping cart or continue exploring other categories. 

2. If the customer has added a category to their favorites list, it will be saved for future visits to the app. 

3. Any sorting or filtering preferences chosen by the customer will be applied to the displayed products within the selected category. 

4. The customer receives an on-screen confirmation message for successful actions, such as adding a category to favorites or applying filters, and the system updates the display accordingly. 


## Use Case Name: Shopping Cart

**Actor:** Customer 

**Scenario/Description:** 

1. The customer wants to manage their shopping cart, review items, make modifications, and proceed to checkout.

2. The customer clicks on the shopping cart icon or navigates to the shopping cart page to view its contents. 

3. The system displays a list of items currently in the customer's shopping cart, including product names, quantities, prices, and a subtotal for each item. 

4. The customer can review the contents of the shopping cart and make modifications: 

5. The customer can adjust the quantity of each item in the cart (e.g., increase or decrease the quantity). 

6. The customer can remove specific items from the cart. 

7. The customer can continue shopping and add more items to the cart by clicking on the "Continue Shopping" button. 

7. The customer can view the total price of all items in the cart, including any applicable taxes or discounts. 

8. The customer can choose to proceed to checkout to complete the purchase. 

9. The system guides the customer through the checkout process, which may include providing shipping information, selecting a payment method, and reviewing the order details. 

10. The customer can confirm the order and make the payment. 

**Exceptions:** 

1. If the customer's shopping cart is empty, the system should display a message indicating that the cart is empty. 

2. If the customer's session times out or they log out, their shopping cart contents will be saved, and they can retrieve it by logging back in. 

**Precondition:** 

1. The customer has conducted a product search and applied filters if desired. 

2. The customer is logged into their account on the online shopping application. 

3. The customer has added items to their shopping cart. 

4. The customer has not completed the purchase process yet. 

**Postcondition:**

1. After completing the purchase, the selected products are removed from the shopping cart, and the system generates an order confirmation for the customer. 

2. The customer can continue shopping and adding items to their cart for future purchases. 

3. The customer can navigate to other sections of the application while retaining the items in their shopping cart for the current session. 

4. If the customer logs out and logs back in, their previous shopping cart contents are restored for their convenience. 

5. The shopping cart is updated to reflect any changes made by the customer during the management process. 

## Use Case: Search and Filter Products

**Actor:** Customer

**Scenario:** The customer initiates a product search by entering keywords, such as product name or
category, into the search bar.
* The system displays a list of products that match the search criteria.
* The customer can further refine the search results by using various filters, such as price range, brand,
size, color, and customer ratings.
* The customer applies one or more filters, and the system updates the product list to show only items that
meet the selected filter criteria.
* The customer can also sort the products based on criteria like price (ascending or descending),
popularity, or newest arrivals.
* The customer can click on a product to view its details, add it to their shopping cart, or proceed to
checkout.

**Exceptions:**

* If there are no products that match the search criteria, the system should display a message indicating
that no results were found.
* If the customer's session times out or they log out, they will need to log back in and repeat the search
and filtering process.

**Preconditions:**

* The customer is logged into their account on the online shopping application.
* The customer is on the homepage or a relevant product listing page.
Main Success Scenario:

**Postconditions:**

*The customer can continue to browse and interact with the filtered and sorted product list, adding items
to their cart or wish list.
*The customer can navigate to other sections of the application while retaining the applied search and
filter settings.
*If the customer makes a purchase, the selected products are added to their shopping cart, and the
system updates the cart accordingly.

## Use Case: Payment Methods

**Actor:** Customer

**Scenario:**
* The customer selects the "Payment Methods" option from their account settings.

* The system displays a list of the customer's existing payment methods, if any, which may include
credit/debit cards, digital wallets, or saved bank accounts.

* The customer has the option to perform various actions on their payment methods:

* Add a New Payment Method: The customer selects this option to add a new payment method, such as a
credit card or digital wallet. They enter the necessary details, including card number, expiration date,
CVV, and billing address. Alternatively, for digital wallets, they may link their account or provide the
necessary credentials.

* Edit a Payment Method: The customer selects an existing payment method and chooses the "Edit"
option. They can update the payment method's details, such as changing the expiration date or billing
address.

* Delete a Payment Method: The customer selects an existing payment method and chooses the "Delete"
or "Remove" option to remove the payment method from their account.

**Preconditions:**

* The customer is logged into their account on the online shopping application.
* The customer has navigated to the "Payment Methods" section in their account settings.
Main Success Scenario:

**Exceptions:**

* If there are no existing payment methods, the system should inform the customer that they need to add a
payment method before making a purchase.

* If there are technical issues while adding, editing, or deleting a payment method, the system should
display an error message and provide instructions for the customer to try again later or contact customer
support.

**Postconditions:**

* After adding, editing, or deleting a payment method, the system updates the customer's account settings
to reflect the changes.

* If the customer sets a default payment method, the system marks that payment method as the default for
future transactions.

* The customer receives an on-screen confirmation message for successful actions (add, edit, delete) and
sees the updated list of payment methods.

## Use case : Customer service 

**Actor :** customer 

**Scenario :** Customer service scenarios encompass typical and often stressful situations that customer service representatives or account managers come across in their daily work.
 
This scenario illustrates a typical customer service interaction in an e-commerce website, focusing on the process of returning a product and requesting a refund. It involves various stages, including authentication, return request initiation, approval, return shipping, and refund processing, all of which aim to provide a smooth and satisfactory customer experience.

**Exception :**
Speed and accuracy are key when it comes to communications, more so when it comes to e-Commerce  customer service. Here some examples are :
Product quality issues, delay shipment ,billing and payment errors , out of stock items ,lost of missing packages , complex returns ,privacy and data security concern, high value orders ,international orders , technical glitches . 

Handling exceptions effectively is crucial for maintaining customer trust and satisfaction in e-commerce. It requires clear communication, problem-solving skills, and a willingness to go above and beyond to resolve issues and meet customer needs.

**Preconditions:**
Here are some examples of preconditions in the context of an e-commerce customer service:
1. Authentication: Before accessing customer service features, the user may need to log in or provide some form of authentication, such as a username and password.
2. Inventory Check: When a customer requests a return or exchange, a precondition might be to check if the product they want to return is still within the return window and is in an acceptable condition.
3. Payment Status: If a customer wants to track an order, the precondition could be that the payment for the order has been successfully processed.
4. Availability of Support Agents: If the customer wants to initiate a live chat or phone call with a support agent, a precondition may be to check if there are available agents to assist.

**Postconditions:**
In the context of an e-commerce customer service system, some postconditions might include:
1. Order Update: After a customer submits a request to cancel an order, the postcondition should be that the order status is updated to "canceled," and any associated funds are refunded.
2. Password Reset: After a customer successfully resets their password, the postcondition would be that the customer can now log in using the new password.
3. Return Request: After a customer submits a return request and it's approved, the postcondition should include updating the order status and providing return shipping instructions.
4. Chat Session Closure: When a customer support chat session ends, the postconditions would be to record the session's details, including the chat transcript and resolution status.


## Use case : My Account 

**Actor :** Customer 

**Scenario :** customer can manage their order history and personal data and its an online website. And it will help trace the customer for their order and saved their information and number .it will saved our data .

**Exception :** 
Handling these exceptions effectively is critical for ensuring a positive user experience and the security of user accounts in an e-commerce website's "My Account" feature. It helps users understand and resolve issues they encounter while using the platform. 

Invalid Login Credentials , Account Lockout, Session Timeout ,Duplicate Email or Username , Invalid Input Data ,Payment Failure, Order Confirmation Error, Database Connection Failure ,Server Downtime , Security Breach Attempt these are the exception of my account .


**Preconditions**
In the case of the "My Account" feature on your e-commerce website, some typical preconditions might include:
* User Authentication:
Preconditions might require that the user is logged in or authenticated with a valid username and password before accessing the "My Account" section. 
* Availability of User Data:
The system should have the user's data already stored in the database. Preconditions ensure that the user's data exists and can be retrieved or modified.
* Internet Connectivity:
Preconditions may also include checking that the user has an active internet connection since most e-commerce websites require online connectivity for * account management.
* Valid Input Data: When updating account information, preconditions may include verifying that the data provided by the user  is in the correct format and meets certain validation criteria.
**Postconditions:** 
 In the context of the "My Account" feature, here are some typical postconditions:
* Updated User Information:
After successfully updating their account information, the postcondition would be that the user's information in the database has been updated with the new values .
* Order History Updated: 
If the user places an order or cancels an order from the "My Account" section, the postcondition could include an updated order history, showing the new order or reflecting the cancellation.
* Notification Confirmation:
If the user adjusts notification preferences, the postcondition may include confirming that the user will receive notifications based on the selected preferences.
* Logout and Session Management:
When the user chooses to log out, the postcondition would ensure that the user is logged out securely, and their session is terminated.

## Use case: Order

**Actor:** Customer

**Scenario:** The customer wants to check the status, history, refund options, etc of their order
To do so he goes to home page my accounts and orders. 

**Exceptions:**

* If there is user error during account creation account will not be created.
* If there is error connecting to database it will fail.

**Precondition:**
* To see orders one must have an account.
* User must be logged into his/her accounts to see the option of my account/ orders.
* Order history must be retrieved from the database.

**Postcondition:**

* After going into the page a user can then see their orders.
* Order history must be not be alter-able by user.


## Use case: Return & Refund

**Actor:** Customer
**Scenario:** A customer is not happy with the product or there are issues with the product so he or she wants to get a refund. 

So, they have to first login to the website and go to my orders and request a refund from there


**Exception:**

* If there is an error with the database accessing the user’s request it will not be completed.
 
* If the payment gateway is receiving an error for payment refund the refund will not be completed.

**Precondition:**

* A product must be purchased first.
* A product has to be refunded in a set time. Eg. Can’t be refund after 1 year.
product payment is cleared no due payments.

**Postcondition:**

* A confirmation OTP will be sent to confirm the refund.
* Message will popup apologizing with the experience and setting them back to the product page

# SEQUENCE DIAGRAM
### SHOPPING CART
![](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/Add%20Cart%20SequenceD%20(1).png)
### Payment Methods
![mm](https://github.com/ayesha-rahman30/E-commerce-site/assets/52399506/00e98042-5d22-4f71-a681-88ea05f39e93)
### Customer Service
![](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/MerajunSd.jpg)
### Return and Refund
![](https://github.com/ayesha-30/E-commerce-site/blob/main/Image_wiki_Hridy/SakibSd.png)


# CLASS DIAGRAM
![377221048_302035842685116_1514779675188434192_n](https://github.com/ayesha-rahman30/E-commerce-site/assets/86681056/c5a0d539-dae5-4ca3-8b5f-d2ec16810402)


 


