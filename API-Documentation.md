### 5. API Documentation

**Overview of the API Endpoints**

The Wishlist Website provides a RESTful API for managing wishlist items. Below are the key endpoints available:

1. **GET /api/wishlist**
   - Retrieve a list of all wishlist items.

2. **POST /api/wishlist**
   - Add a new item to the wishlist.
   - **Request Body**:
     ```json
     {
       "name": "Item Name",
       "description": "Item Description"
     }
     ```

3. **PUT /api/wishlist/:id**
   - Update an existing wishlist item by ID.
   - **Request Body**:
     ```json
     {
       "name": "Updated Item Name",
       "description": "Updated Description"
     }
     ```

4. **DELETE /api/wishlist/:id**
   - Delete a wishlist item by ID.

**Request and Response Examples**

- **GET /api/wishlist**
  - **Request**:
    ```http
    GET /api/wishlist
    ```
  - **Response**:
    ```json
    [
      {
        "id": "1",
        "name": "Item 1",
        "description": "Description of Item 1"
      },
      {
        "id": "2",
        "name": "Item 2",
        "description": "Description of Item 2"
      }
    ]
    ```

- **POST /api/wishlist**
  - **Request**:
    ```http
    POST /api/wishlist
    Content-Type: application/json
    
    {
      "name": "New Item",
      "description": "Description of the new item"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Item added successfully",
      "item": {
        "id": "3",
        "name": "New Item",
        "description": "Description of the new item"
      }
    }
    ```

**Authentication and Error Handling**

- **Authentication**:
  - All API requests (except for login) require a valid JWT token. Include the token in the Authorization header:
    ```http
    Authorization: Bearer <your_jwt_token>
    ```

- **Error Handling**:
  - The API returns error messages in a consistent format. For example:
    - **Invalid Token**:
      ```json
      {
        "error": "Unauthorized",
        "message": "Invalid or expired token"
      }
      ```
    - **Not Found**:
      ```json
      {
        "error": "Not Found",
        "message": "Item not found"
      }
      ```

This documentation provides a comprehensive overview of the API endpoints, enabling developers to interact with the Wishlist Website effectively.