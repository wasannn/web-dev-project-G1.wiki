### 4. Configuration

**Information on Configuration Options**

The Wishlist Website allows several configuration options that can be set in the `.env` file. These configurations help customize the application to meet your needs.

**Key Configuration Options:**

1. **MongoDB Connection String**
   - Specify the URI for connecting to your MongoDB database.
   - Example:
     ```
     MONGODB_URI=mongodb://username:password@host:port/database
     ```

2. **JWT Secret**
   - Set a secret key for JWT authentication.
   - Example:
     ```
     JWT_SECRET=your_jwt_secret_key
     ```

3. **Port Number**
   - Define the port on which the application will run (default is 3000).
   - Example:
     ```
     PORT=3000
     ```

**Examples of Configuration Files**

Here’s an example of a typical `.env` file:

```
# MongoDB Connection
MONGODB_URI=mongodb://localhost:27017/wishlist

# JWT Secret Key
JWT_SECRET=mysecretkey

# Application Port
PORT=5200
```

By customizing these options in your `.env` file, you can configure the Wishlist Website to suit your environment and requirements.