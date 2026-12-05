# TWC-Library-Skills-Assessment

Library Management System
A web application for browsing, searching, renting, and reviewing library books. Users sign up as either a Librarian or a General User, and the features available to them depend on that role.
---
Table of Contents
Features
User Roles
Rental Rules
Getting Started
Usage
Tech Stack
Project Structure
Contributing
License
---
Features
Authentication
Register, log in, and log out.
During registration, users choose whether they are a Librarian or a General User.
Available Books (Landing Page)
The first page users see after logging in.
Displays a list of books showing Title, Author, Category, and Cover Image.
Search
Search for books by any text partially contained in the book's title.
Sort
Sort the book list by Title or Author.
Pagination
Pagination is displayed when there are more than 8 books.
Featured Books
A dedicated list of featured books showing Title, Author, Category, and Cover Image.
Book Details
Selecting a book opens a detail view with the book's information and its reviews.
Reviews
Both Librarians and General Users can leave a review on a book.
A review consists of a short message and a rating from 1 to 5 stars.
My Rentals
Shows every book the currently logged-in user has checked out.
All Rentals (Librarians only)
Shows every book that any user has checked out.
This option is visible only to Librarians.
---
User Roles
Capability	General User	Librarian
Register / log in / log out	✅	✅
Browse, search, sort books	✅	✅
View book details and reviews	✅	✅
Leave a review (1–5 stars)	✅	✅
Check out an available book	✅	✅
Check in a book they checked out	✅	✅
View My Rentals	✅	✅
View All Rentals	❌	✅
Create a new book	❌	✅
Edit book details	❌	✅
Delete a book	❌	✅
---
Rental Rules
There is only one copy of each book.
A book can be checked out only if it is available.
A book is checked out for 5 days.
A book can be checked in only if it is currently checked out.
Both General Users and Librarians can check in only the books they checked out themselves.
---
Getting Started
Prerequisites
> Update this section to match your stack.
Node.js (v18 or later) and npm
A database (e.g., PostgreSQL, MySQL, or MongoDB)
Installation
```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env
# Edit .env with your database connection and secret values

# 4. Run database migrations / seed data (if applicable)
npm run migrate
npm run seed

# 5. Start the development server
npm run dev
```
The app will be available at `http://localhost:3000` (update if your port differs).
Environment Variables
Variable	Description
`DATABASE_URL`	Connection string for the database
`JWT_SECRET`	Secret used to sign auth tokens
`PORT`	Port the server runs on (optional)
---
Usage
Register a new account and select your role (Librarian or General User).
Log in to land on the Available Books page.
Use the search bar to find books by title, and the sort control to order by Title or Author.
Click a book to see its details and reviews, check it out, or leave a review.
Visit My Rentals to see and check in the books you currently have.
Librarians can also create, edit, and delete books and open All Rentals to see every checked-out book.
---
Tech Stack
> Replace with the technologies used in your project.
Frontend: e.g., React, Vue, Angular
Backend: e.g., Node.js / Express, Django, Spring Boot
Database: e.g., PostgreSQL, MongoDB
Authentication: e.g., JWT, sessions
---
Project Structure
> Adjust to reflect your actual layout.
```
├── client/          # Frontend application
├── server/          # Backend API
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── middleware/
├── .env.example     # Example environment variables
└── README.md
```
---
Contributing
Fork the repository.
Create a feature branch: `git checkout -b feature/your-feature`.
Commit your changes: `git commit -m "Add your feature"`.
Push to the branch: `git push origin feature/your-feature`.
Open a Pull Request.
---
License
This project is licensed under the MIT License.
