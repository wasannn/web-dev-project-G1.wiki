### 3. Usage

**Detailed Instructions on How to Use the Project**

1. **Accessing the Application**
   - Once the application is running, open your web browser and navigate to `http://localhost: 5200` (or the port you specified).

2. **Admin Login**
   - Log in using your admin credentials. If this is your first time, ensure you have set up the authentication correctly in your `.env` file.

3. **Managing Wishlist Items**
   - **Add an Item**: 
     - Click on the "Add Item" button.
     - Fill in the required details (name, description, etc.) and submit the form.
   - **Update an Item**: 
     - Select the item from the list, make your changes, and save.
   - **Delete an Item**: 
     - Click the "Delete" button next to the item you want to remove.

**Code Examples or Command-Line Usage**
- For command-line interactions, you can use:
   ```bash
   npm start  # To run the application
   ```
- Example of adding an item via API (if applicable):
   ```bash
   POST /api/wishlist
   {
     "name": "New Item",
     "description": "Description of the new item"
   }
   ```

**Screenshots or GIFs**
- Consider including screenshots or GIFs to visually demonstrate the steps. For example:
  - Screenshot of the login page.
  - GIF showing the process of adding an item to the wishlist.

By following these instructions, users will be able to navigate and utilize the Wishlist Website effectively.