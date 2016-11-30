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
	shoppingListEntity.price, 
	shoppingListEntity.productQty);
<br>
shoppingListDetailsManager.addShoppingListDetails(shoppingListDetails);
<br>
}
<br>
ShoppingListEntity entity has attributes: 
**productPrice, productQuantity from DB table shopping_list_details**  