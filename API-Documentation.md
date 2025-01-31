### 5. API Documentation

**Overview of the API Endpoints**

The Wishlist Website provides a RESTful API for managing wishlist items. Below are the key endpoints available:

1. **GET /api/posts**
   - Retrieve a list of all wishlist items.

2. **POST /api/posts**
   - Add a new item to the wishlist.
   - **Request Body**:
     ```json
     {
       "name": "Item Name",
       "description": "Item Description"
     }
     ```

3. **PUT /api/posts/:id**
   - Update an existing wishlist item by ID.
   - **Request Body**:
     ```json
     {
       "name": "Updated Item Name",
       "description": "Updated Description"
     }
     ```

4. **DELETE /api/posts/:id**
   - Delete a wishlist item by ID.

**Request and Response Examples**

- **GET /api/posts**
  - **Request**:
    ```http
    GET /api/post
    ```
  - **Response**:
    ```json
    [
    {
        "_id": "679c9e662a61ec663218aaba",
        "title": "Eid gift",
        "body": "lego :) ",
        "link": "https://lego.saudiblocks.com/saudi-en/hogwarts-castle-and-grounds-76419?gad_source=1&gclid=Cj0KCQiAhvK8BhDfARIsABsPy4iyAKlg_Jo0CUPTAhKXeWk6FPo-IrA6y8dCA_zsoZrYVxmiTD3-bJYaAkcnEALw_wcB",
        "createdAt": "2025-01-31T09:56:54.140Z",
        "updatedAt": "2025-01-31T09:56:54.140Z",
        "__v": 0
    }
    ]
    ```

- **POST /api/posts**
  - **Request**:
    ```http
    POST /api/posts
    Content-Type: application/json
    
    {
         "title": "Eid gift",
        "body": "lego :) ",
        "link": "https://lego.saudiblocks.com/saudi-en/hogwarts-castle-and-grounds-76419?gad_source=1&gclid=Cj0KCQiAhvK8BhDfARIsABsPy4iyAKlg_Jo0CUPTAhKXeWk6FPo-IrA6y8dCA_zsoZrYVxmiTD3-bJYaAkcnEALw_wcB",
        "createdAt": "2025-01-31T09:56:54.140Z"
    }
    ```
  - **Response**:
    ```json
    200 OK
    ```

**Authentication and Error Handling**

- **Authentication**:
  - All API requests (except for login and GET) require a valid JWT token. Include the token in the Authorization header:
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