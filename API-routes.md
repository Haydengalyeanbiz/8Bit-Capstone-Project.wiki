# Listings

## Get All Listings
- Endpoint: "/"
- Method: GET
- Description: Retrieves all listings available in the database.
-Respose: 
```json
"listings": [
    {
        "id": 1,
        "user_id": 1,
        "title": "Sample Listing",
        "description": "A great product",
        "price": 100,
        "quantity": 10,
        "image_url": "https://example.com/image.jpg",
        "categories" : []
    },
    ...
]
```

## Get All Listings by User
- Endpoint: "/user/<int:user_id>"
- Method: GET
- Description: Retrieves all listings created by a specific user.
- Response: 
```json
{
    "listings": [
        {
            "id": 1,
            "user_id": 1,
            "title": "Sample Listing",
            "description": "A great product",
            "price": 100,
            "quantity": 10,
            "image_url": "https://example.com/image.jpg",
            "categories" : []
        },
        ...
    ]
}
```
## Get a Single Listing
- Endpoint: "/<int:id>"
- Method: GET
- Description: Retrieves the details of a single listing by its ID.
- Response: 
```json
{
   "id": 1,
   "user_id": 1,
   "title": "Sample Listing",
   "description": "A great product",
   "price": 100,
   "quantity": 10,
   "image_url": "https://example.com/image.jpg",
    "categories" : []
}
```
- Error Response:
```json 
{
    "error": "Listing not found"
}
```

## Create a New Listing
- Endpoint: "/new"
- Method: POST
- Description: Creates a new listing. Requires authentication.
- Request Body:
> * title (string) - The title of the listing (required).
> * description (string) - The description of the listing (required).
> * price (float) - The price of the listing (required).
> * quantity (integer) - The quantity available for the listing (required).
> * image (file) - An image file for the listing (required).
> * categories (array of integers) - IDs of categories to associate with the listing (optional).
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "title": "Sample Listing",
    "description": "A great product",
    "price": 100,
    "quantity": 10,
    "image_url": "https://example.com/image.jpg",
    "categories" : ["Xbox"]
```
- Error Response:
```json 
{
    "errors": {
        "title": ["Title is required"],
        "price": ["Price must be greater than 0"],
        "image": ["Image file is required"]
    }
}
```

## Update a Listing
- Endpoint: "/<int:id>/edit"
- Method: PUT
- Description: Updates an existing listing. Requires authentication and ownership of the listing.
- Request Body:
> * title (string) - The title of the listing (required).
> * description (string) - The description of the listing (required).
> * price (float) - The price of the listing (required).
> * quantity (integer) - The quantity available for the listing (required).
> * image (file) - An image file for the listing (required).
> * categories (array of integers) - IDs of categories to associate with the listing (optional).
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "title": "Updated Listing Title",
    "description": "Updated description",
    "price": 150,
    "quantity": 20,
    "image_url": "https://example.com/new_image.jpg",
    "categories" : ["Xbox"]
}
```
- Error Response: 
- 403 user is not the owner
```json
{
    "error": "Unauthorized"
}
```
- 404 listing is not found: 
```json
{
    "error": "Listing not found"
}
```
## Delete a Listing
- Endpoint: "/<int:id>"
- Method: DELETE
- Description: Deletes an existing listing. Requires authentication and ownership of the listing.
- Response:
```json
{
    "message": "Listing deleted successfully"
}
```
- Error Response: 
- 404 listing is not found: 
```json 
{
    "error": "Listing not found"
}
```
# Reviews

## Create a Review
- Endpoint: "/<int:listing_id>"
- Method: POST
- Description: Allows an authenticated user to create a review for a specific listing.
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "listing_id": 1,
    "rating": 5,
    "comment": "Great listing!"
}
```
- Error Response:
- 400 if validation fails:
```json
{
    "errors": {
        "rating": ["Rating is required"],
        "comment": ["Comment is required"]
    }
}
```
## Get All Reviews for a Listing
- Endpoint: "/<int:listing_id>"
- Method: GET
- Description: Retrieves all reviews associated with a specific listing.
- Response: 
```json
{
    "reviews": [
        {
            "id": 1,
            "user_id": 1,
            "listing_id": 1,
            "rating": 5,
            "comment": "Great product!"
        }
    ]
}
```
## Update a Review
- Endpoint: "/<int:review_id>"
- Method: PUT
- Description: Updates an existing review. The user must be authenticated and the owner of the review.
- Request body:
> * rating (integer) - The new rating for the listing (optional).
> * comment (string) - The new comment about the listing (optional).
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "listing_id": 1,
    "rating": 4,
    "comment": "Good product, but could be better."
}
```
- Error Response: 
- 403 if the user is not the review owner:
```json
{
    "error": "Unauthorized"
}
```
- 404 Review not found:
```json
{
    "error": "Review not found"
}
```
- 400 validation fails:
```json 
{
    "errors": {
        "rating": ["Rating must be between 1 and 5"]
    }
}
```
## Get All Reviews by a User
- Endpoint: "/user/<int:user_id>"
- Method: GET
- Description: Retrieves all reviews created by a specific user.
- Response: 
```json
{
    "reviews": [
        {
            "id": 1,
            "user_id": 1,
            "listing_id": 1,
            "rating": 5,
            "comment": "Great product!"
        }
    ]
}
```
## Delete a Review
- Endpoint: "/<int:review_id>"
- Method: DELETE
- Description: Deletes a review. The user must be authenticated and the owner of the review.
- Response:
```json 
{
    "message": "Review deleted"
}
```
- Error Responses: 
- 403 the user is not the review owner:
```json
{
    "error": "Unauthorized"
}
```
- 404 Review not Found:
```json 
{
    "error": "Review not found"
}
```

#Shopping Cart

## Get Cart
- Endpoint: "/<int:id>
- Method: GET
- Description: Retrieves the cart for a specific user by their ID. If the user does not have a cart, one will be created for them.
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "cart_items": [
        {
            "id": 1,
            "listing_id": 1,
            "quantity": 2,
            ...
        }
    ]
}
```

## Add to Cart
- Endpoint: "/add"
- Method: POST
-Description: Adds a listing to the authenticated user's cart or increases the quantity of an existing item. If no cart exists for the user, a new one is created.
- Request Body:
> * listing_id (integer) - The ID of the listing to add to the cart.
> * quantity (integer) - The quantity to add to the cart (defaults to 1).
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "cart_items": [
        {
            "id": 1,
            "listing_id": 1,
            "quantity": 2,
            ...
        }
    ]
}
```
- Error Responses:
- 404 Listing is not found:
```json
{
    "error": "Listing not found"
}
```
- 400 if there isn't enough stock for the requested quantity:
```json
{
    "error": "Not enough quantity available"
}
```

## Update Cart Item
- Endpoint: "/<int:item_id>"
- Method: PUT
- Description: Updates the quantity of a specific item in the cart.
- Request Body:
> * quantity (integer) - The new quantity for the cart item.
- Response: 
```json
{
    "id": 1,
    "listing_id": 1,
    "quantity": 3,
    ...
}
```
- Error Responses: 
- 404 if  the cart item is not found:
```json
{
    "error": "Cart item not found"
}
```
- 403 if the user is not authorized to update the item:
```json
{
    "error": "Unauthorized"
}
```
- 400 if the quantity exceeds available stock:
```json
{
    "error": "Quantity must be greater than 0"
}
```

## Remove from Cart
- Endpoint: "/<int:item_id>"
- Method: DELETE
- Description: Removes a specific item from the cart.
- Response:
```json
{
    "message": "Item removed from cart"
}
```
- Error Responses: 
- 404 if the cart item is not found: 
```json 
{
    "error": "Cart item not found"
}
```
- 403 if the user is not authorized to remove the item:
```json
{
    "error": "Unauthorized"
}
```
## Clear Cart
- Endpoint: "/clear"
- Method: DELETE
- Description: Clears all items from the authenticated user's cart.
- Response: 
```json
{
    "message": "Cart cleared"
}
```
- Error Responses: 
- 404 if the cart is not found:
```json 
{
    "error": "Cart not found"
}
```

# Wishlist

## Get User Wishlist
- Endpoint: "/<int:user_id>"
- Method: GET
- Deescriiption: Retrieves the wishlist for the authenticated user. If the wishlist is empty, an empty array is returned.
- Response:
```json
[
    {
        "id": 1,
        "user_id": 1,
        "listing_id": 1,
        ...
    }
]
```
- Error Responses:
- 403 if the user tries to access another user's wishlist:
```json
{
    "error": "Unauthorized"
}
```
## Add to Wishlist
- Endpoint: "/add"
- Method: POST
- Description: Adds a new item to the authenticated user's wishlist. If the item is already in the wishlist, it returns an error.
- Response: 
```json
{
    "id": 1,
    "user_id": 1,
    "listing_id": 1,
    ...
}
```
- Error Responses:
- 400 if the item is already in the wishlist:
```json
{
    "error": "Item already in wishlist"
}
```
- 400 if form validation fails:
```json
{
    "errors": {
        "listing_id": ["Listing ID is required"]
    }
}
```
## Delete from Wishlist
- Endpoint: "/<int:item_id>/delete"
- Method: DELETE
- Description: Removes a specific item from the authenticated user's wishlist.
- Response: 
```json
{
    "id": 1,
    "message": "Item removed from wishlist"
}
```
- Error Responses:
- 404 if the wishlist item is not found:
```json
{
    "error": "Wishlist item not found"
}
```
- 403 if the user tries to remove an item that isn't in their own wishlist:
```json
{
    "error": "Unauthorized"
}
```