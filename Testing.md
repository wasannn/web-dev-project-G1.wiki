
### 7. Testing

#### Instructions on How to Run Tests

To ensure the functionality and reliability of the Wishlist Website, you can run the tests using the following steps:

1. **Navigate to the Project Directory**
   - Open your terminal and change to the project directory:
     ```bash
     cd wishlist-app
     ```

2. **Run the Tests**
   - Install Jest by running:
     ```bash
     npm install --save-dev jest
     ```
   - Update the `package.json` file to include the test script:
     ```json
     "scripts": {
       "test": "jest",
       "start": "node app.js",
       "dev": "nodemon app.js"
     }
     ```
   - Execute the following command to run the test suite:
     ```bash
     npm test
     ```

3. **View Test Results**
   - After running the tests, you will see the results in the terminal, including the number of tests passed and failed.

#### Explanation of the Testing Framework Used

- **Testing Framework**: The Wishlist Website uses **Jest** as the testing framework. Jest is a popular testing library for JavaScript applications, providing a simple and intuitive API for writing tests.

- **Features of Jest**:
  - **Easy to Use**: Jest requires minimal configuration and comes with built-in assertions.
  - **Snapshot Testing**: Snapshot Testing is a method for testing components by capturing their output at a specific point in time and storing it. When running tests later, the new outputs are compared with the previous snapshots. If there are changes, you'll be alerted, which helps you determine whether the changes are intentional or the result of an unexpected error.
  - **Mocking Functions**: Jest allows you to mock functions and modules, making it easier to isolate tests.
  - **Code Coverage**: Jest includes built-in code coverage reporting to help identify untested parts of your code.

By including this information in your wiki, you provide clear guidelines for users and developers on how to conduct testing on the application.