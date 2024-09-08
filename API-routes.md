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