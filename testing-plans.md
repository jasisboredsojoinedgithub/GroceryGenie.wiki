As the dedicated tester of the Grocery Genie project, my goal was to ensure the application works seamlessly across its core functionalities, covering both frontend and backend features. I focused on manual testing, API validation, and database integrity checks across all sprints. Each user flow was tested for expected behavior, edge cases, and data consistency.

Test Objectives
- Validate user interactions like registration, login, and profile updates.
- Ensure the inventory system reflects accurate CRUD operations.
- Test image upload and analysis endpoints for correct grocery detection.
- Verify the recipe suggestion API produces meaningful results.
- Confirm data stored in the PostgreSQL database reflects frontend/API operations.

Testing Methods
1. Manual UI Testing
- Performed testing via browser for:
- Login/Registration form validation (e.g., empty fields, invalid inputs, mismatched passwords).
- Profile updates, including uploading images and checking fallback behavior.
- Navigation flow between pages (register → login → dashboard → profile).
- Grocery item management (adding, editing, viewing items in inventory).
2. API Testing (Postman + Python)
- Used Postman to manually hit endpoints and validate JSON responses.
  Tested:
- POST /auth/register – with valid and duplicate users.
- POST /auth/login – with correct/incorrect credentials.
- GET/POST /inventory – to add and fetch grocery data.
- POST /grocery_analyze – to verify image-based grocery recognition.
- POST /analyze – to confirm recipe generation logic with sample inventory.
3. Database Testing (psql CLI)
- Connected to PostgreSQL to verify that:
- User data is inserted correctly (no duplicates, proper password hashing).
- Groceries added via UI/API are reflected in the items table.
- Deletion or update operations are consistent with frontend behavior.
- Recipe suggestions don’t modify inventory data unexpectedly.

***

- Sprint 1  Manual UI Testing, DB Validation
- Sprint 2  Postman API Testing + Browser UI
- Sprint 3  Postman, Database Query Check


