shopingListManager.addShopping(shoppingListEntity) {

Product product =ShoppoingListEntity.getProduct();
**productManager.addProduct(product);**

**shoppingListEntityManager.addShopping(shoppingListEntity);**

shoppingListDetails = new ShoppingListDetails (
	shoppingListEntityID, 
	product.productID,
	 product.price, 
	product productQty);

shoppingListDetailsManager.addShoppingListDetails(shoppingListDetails);
<br>}

Product entity has attributes: 
**price, quantity from DB table shopping_list_details**  