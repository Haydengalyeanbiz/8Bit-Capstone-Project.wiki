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