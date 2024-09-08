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
-Response: 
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
-Response:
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
Endpoints
1. Create a Review
Endpoint: POST /<int:listing_id>

Method: POST

Description: Allows an authenticated user to create a review for a specific listing.

Path Parameters:

listing_id (integer) - The ID of the listing being reviewed.
Request Body:

rating (integer) - The rating for the listing (required).
comment (string) - The comment about the listing (required).
Response Example:

json
Copy code
{
    "id": 1,
    "user_id": 1,
    "listing_id": 1,
    "rating": 5,
    "comment": "Great listing!",
    ...
}
Error Response:

400 if validation fails:
json
Copy code
{
    "errors": {
        "rating": ["Rating is required"],
        "comment": ["Comment is required"]
    }
}
2. Get All Reviews for a Listing
Endpoint: GET /<int:listing_id>

Method: GET

Description: Retrieves all reviews associated with a specific listing.

Path Parameters:

listing_id (integer) - The ID of the listing whose reviews are being fetched.
Response Example:

json
Copy code
{
    "reviews": [
        {
            "id": 1,
            "user_id": 1,
            "listing_id": 1,
            "rating": 5,
            "comment": "Great product!",
            ...
        },
        ...
    ]
}
3. Update a Review
Endpoint: PUT /<int:review_id>

Method: PUT

Description: Updates an existing review. The user must be authenticated and the owner of the review.

Path Parameters:

review_id (integer) - The ID of the review to be updated.
Request Body:

rating (integer) - The new rating for the listing (optional).
comment (string) - The new comment about the listing (optional).
Response Example:

json
Copy code
{
    "id": 1,
    "user_id": 1,
    "listing_id": 1,
    "rating": 4,
    "comment": "Good product, but could be better.",
    ...
}
Error Responses:

403 if the user is not the owner:
json
Copy code
{
    "error": "Unauthorized"
}
404 if the review is not found:
json
Copy code
{
    "error": "Review not found"
}
400 if validation fails:
json
Copy code
{
    "errors": {
        "rating": ["Rating must be between 1 and 5"]
    }
}
4. Get All Reviews by a User
Endpoint: GET /user/<int:user_id>

Method: GET

Description: Retrieves all reviews created by a specific user.

Path Parameters:

user_id (integer) - The ID of the user whose reviews are being fetched.
Response Example:

json
Copy code
{
    "reviews": [
        {
            "id": 1,
            "user_id": 1,
            "listing_id": 1,
            "rating": 5,
            "comment": "Great product!",
            ...
        },
        ...
    ]
}
5. Delete a Review
Endpoint: DELETE /<int:review_id>

Method: DELETE

Description: Deletes a review. The user must be authenticated and the owner of the review.

Path Parameters:

review_id (integer) - The ID of the review to be deleted.
Response Example:

json
Copy code
{
    "message": "Review deleted"
}
Error Responses:

403 if the user is not the owner:
json
Copy code
{
    "error": "Unauthorized"
}
404 if the review is not found:
json
Copy code
{
    "error": "Review not found"
}