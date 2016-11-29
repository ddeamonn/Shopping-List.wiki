shoppingListManager.addShopping(shoppingListEntity) {

Product product =ShoppingListEntity.getProduct();
<br>
**productManager.addProduct(product);**
<br>
**shoppingListEntityManager.addShopping(shoppingListEntity);**
<br>
shoppingListDetails = new ShoppingListDetails (
	shoppingListEntityID, 
	product.productID,
	product.price, 
	product.productQty);
<br>
shoppingListDetailsManager.addShoppingListDetails(shoppingListDetails);
<br>
}
<br>
Product entity has attributes: 
**price, quantity from DB table shopping_list_details**  