### 3. Usage

**Detailed Instructions on How to Use the Project**

1. **Accessing the Application**
   - Once the application is running, open your web browser and navigate to `http://localhost: 5200` .

2. **Admin Login**
   - Log in using your admin credentials. If this is your first time, ensure you have set up the registration from the code.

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
   npm run dev  # To run the application
   ```
- Example of adding an item via API:
   ```bash
   POST /api/wishlist
   {
     "title": "Item Name",
     "body": "Item Description",
     "link": "Item link"
   }
   ```

**Screenshots**

![Screen Shot 2025-01-30 at 9 15 35 PM 2](https://github.com/user-attachments/assets/0c7ab4a9-06ff-4a6a-b382-b52802331793)

