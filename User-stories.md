## User stories:
### 1. Browse the catalog

**Card**: As a user, I want to choose a category of product (ie. books, movies etc). <br>
**Conversation**: The user chooses a category on the sidebar by clicking on an option. <br>
**Conformity**: The user will be able to search for products belonging to the selected category <br>
**Implementation**: SELECT * FROM product WHERE userSelectedCategory = “category” ;

**Card**: As a user, I want to order the products to an order of my choosing. (price low-high, ratings) <br>
**Conversation**: The user picks an ordering from a dropdown. <br>
**Conformity**: The user will be able to see the listed products in the order they chose. <br>
**Implementation**: SELECT * FROM product ORDER BY (price/ratings) DESC/ASC;

**Acceptance Testing**
1. A user clicks on the "Categories" button located on the nav bar
2. A list of categories is displayed where a user can select one
3. When a category is clicked, the user gets redirected to the products page where all products of that category is shown
4. On that page, the user can click on an individual product which will lead them to the individual product page


### 2. Shopping Cart
	
**Card**: As a user, I can view my shopping cart <br>
**Conversation**: The user clicks the shopping cart button. <br>
**Conformity**: The user is brought to a page that shows what is currently sitting in their shopping cart. <br>
**Implementation**: SELECT * FROM shoppingcart WHERE user.id = current account

**Card**: As a user, I add/remove/edit products from my shopping cart <br>
**Conversation**: Add: on the catalog page, a user can click “add to cart”. <br>
                  Remove: on the shopping cart page, a user can click “remove from cart” <br>
                  Edit: on the shopping cart page, a user can click “+” or “-” to change the quantity of the product.                                
**Conformity**: Add: A confirmation popup shows that the product got added to the shopping cart. <br>
                Remove: A confirmation popup shows that the product got removed from the shopping cart. <br>
                Edit: The number next to the product increases or decreases depending on which button the  user clicks. <br>
**Implementation**: Add: INSERT INTO shoppingCart VALUES product.id, . . .;
                    Remove: DELETE FROM shoppingCart WHERE selectedProduct.id = product.id; <br>
                    Edit: UPDATE shoppingCart SET quantity=”. . . ” WHERE user.id = current account; <br>

**Acceptance Testing** <br>
5. On the products page, there is a button "Add to cart" <br>
6. Once the button is pressed, the item is added to the shopping cart <br>
7. To view the shopping cart, there is a "Cart" button located on the nav bar <br>
8. Inside this cart page, all items added to the cart is displayed <br>
9. In this page, the quantity of the item can be changed

### 3. Checkout items

**Card**: As a user, I can checkout. <br>
**Conversation**: The user confirms his/her order details, payment methods. <br>
**Conformity**: The user will be given an order number with a receipt. <br>
**Implementation**: INSERT INTO orders VALUES (order id, productName, price, etc)

**Card**: As a user, I want to edit payment/shipping information. <br>
**Conversation**: The user may want to change his/her payment method and/or shipping address. The user can click a button that directs them to a form to update their info. <br>
**Conformity**: The user will see their updated payment methods and/or shipping address. <br>
**Implementation**: UPDATE account SET paymentMethod = newPamentMethod, shippingAddress = newShippingAddress WHERE account.id = current account.

**Acceptance Testing** <br>
10. On the shopping cart page, there is a "Proceed to Checkout" button <br>
11. Once pressed, the user is redirected to the checkout form where they enter address and payment information <br>
12. When all info is entered, the user clicks on the "Checkout" button <br>
13. A confirmation message is displayed to the user about the successful order.