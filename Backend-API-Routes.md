## Backend API Routes


### Users


* Get the current user : `GET` `api/users/mypage`

* Sign up a user: `POST` `api/user/signup`

* Login a user: `POST` `api/user/login`

* Log out a user: `DELETE` `api/user/logout`

  

### Product Listings


* READ all products: `GET` `api/products`

* READ detail of one product: `GET` `api/products/:id`

* READ all products created by the user: `GET` `api/users/myproducts`

* CREATE a product: `POST` `api/products`

* UPDATE the detail of one product: `PUT` `api/products/:id`

* DELETE one product: `DELETE` `api/products/:id`

  

### Shopping Cart

  

* READ all products in the cart: `GET` `api/cart`

* CREATE a product to the cart: `POST` `api/products/:id/cart`

* UPDATE a product in the cart: `PUT` `api/cart/:id`

* DELETE a product in the cart: `DELETE` `api/cart/:id`

* DELETE all products in the cart: `DELETE` `api/cart` 

### Reviews

* CREATE  a comment / review: `POST` `api/products/:id/reviews`

* READ all comments / reviews for specific product: `GET` `api/products/:id/reviews`

* READ all comments / reviews published by the current user: `GET` `api/users/myreviews`

* UPDATE a comment / review: `PUT` `api/products/:prodId/reviews/:reviewId`

* DELETE a comment / review: `DELETE` `api/reviews/:id`

  
### Search

  READ products filtered by query parametes: `GET` `api/products/search?<query parameters>`

*  Query Parameters:
	* page: integer, minimum:1, default:1
	* size: integer, minimum:1, maximum: 20, default: 20
	* name & description: keyword search, string
	* minPrice: float, optional
	* maxPrice: float,optional
	* ownerId: integer, optional

* Sort rules:
	* Lowest Price First
	* Highest Price First
	* Top Customer Reviews
	* Most Recent Published