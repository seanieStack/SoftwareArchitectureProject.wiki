Functional Requirements
1. User Management & Authentication

- Users can register with student/staff ID, name, email, and password
-  Users can log in securely with email and password
- Users can view and update their profile information
- System assigns three user roles with different permissions:

Students: Borrow up to 5 books for 14 days
Staff: Borrow up to 10 books for 30 days
Admins: Full system access including book management



2. Book Management (Admin Only)

- Admins can add new books with title, author, category, quantity, etc.
- Admins can edit existing book information
- Admins can delete books from the catalog
- Admins can organize books into categories
- All users can view detailed book information and availability status

3. Search & Discovery

- Users can search for books by keyword
- Users can filter books by author
- Users can filter books by title
- Users can filter books by category
- Users can filter to show only available books
- Search results display book details with availability status

4. Borrowing Management

- Users can borrow available books within their borrowing limit
- Users can return borrowed books
- System automatically assigns due dates based on user role
- System calculates overdue fines 
- System prevents borrowing when user has fines exceeding a certain limit
- System maintains a log of all borrowing transactions

5. Notifications

- System sends email reminders before due dates (3 days, 1 day, day of)
- System sends overdue alerts after due date
- System sends confirmation emails when books are borrowed or returned
- Users receive in-app notifications on their dashboard


Non-Functional 

1. Performance

- Pages should load within 2-3 seconds
- System should be able to support a number of users
- System should handle a large catalog of books

2. Security

- All passwords must be encrypted
- System must validate all user inputs to prevent security issues
- System must implement role-based access control

3. Reliability

- System should be able to run smoothly 
- System should handle errors with user-friendly messages

4. Usability

- Interface should be intuitive and require no training for basic operations
- System should support modern web browsers (Chrome, Firefox, Safari, Edge)
- System should meet basic accessibility standards

5. Maintainability

- Code should follow consistent coding standards
- System should use modular architecture for easy updates
- System should include basic error logging for troubleshooting

6. Compliance

- System must comply with data protection regulations (GDPR)
- System must have clear privacy policy and terms of service