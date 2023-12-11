### Testing Options
- **Local Testing:** Use Postman and Visual Studio for local testing.
- **Online Testing:** Access the Swagger UI at [Tx Assignment API](https://txassigmentapi20231210213613.azurewebsites.net/swagger/index.html) for a more convenient testing experience.

### Important Points to Note
1. **GET Methods:** Unauthenticated users are only allowed to use GET methods.
2. **Authentication Token:** After authenticating through the User API, you will receive a token valid for 1 hour. Include this token in your requests by clicking on the "lock" icon in Swagger.
3. **Validation Rules:** The APIs are equipped with extensive validations to prevent misuse and errors. Let's go through the validations for each API.

### Cabinet API Validations
- **General Validations:** Checks for null models, positive cabinet numbers, and non-negative dimensions (position X, Y, Z, width, height, depth).
- **Lane Width Validation:** Ensures no overlapping lanes and that the total width of lanes does not exceed the cabinet's width.
- **Row Height Validation:** Validates if the total height of rows is greater than the cabinet's height.
- **Product Existence Validation:** Each lane's product (SKU) must exist in the database. Duplicate SKUs in the same cabinet are not allowed.

### Product API Validations
- **SKU Validations:** Ensures the JanCode is 13 digits, not null, and contains only digits.
- **General Validations:** Checks for non-null product details, valid URL for images, and non-negative dimensions (width, height, depth, size).
- **Name Validations:** Ensures the product name is provided and does not exceed 255 characters.
- **Shape Validation:** Verifies if the product shape is either 'bottle' or 'can'.

### User API Validations
- **Email Validations:** Checks for non-null, valid email format.
- **Password Validations:** Ensures strong password criteria - at least 8 characters, includes uppercase and lowercase letters, digits, and a non-alphanumeric character.

### Pros and Cons of Validations
- **Pros:**
  - **Safety:** Robust validations enhance the security and integrity of the application.
  - **Data Consistency:** Prevents invalid data entry, maintaining consistency across the database.
- **Cons:**
  - **Complexity and Time:** Cabinet registration can be time-consuming due to the extensive validations, especially for larger cabinets with many lanes and products.

These validations, implemented using the Strategy Pattern, ensure that each API endpoint behaves reliably and securely, thereby enhancing the overall quality and usability of the application.
