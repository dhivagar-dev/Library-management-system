📚 Library Management System

A simple Library Management System built with Node.js, Express, and EJS.
It allows users to add, issue, return, and delete books.

🚀 Features

📖 View all books in a clean table

➕ Add new books with name, author, pages, and price

📌 Issue a book (mark as Issued)

🔄 Return a book (mark as Available)

❌ Delete a book

🛠️ Tech Stack

Backend: Node.js, Express.js

Frontend: EJS (Embedded JavaScript Templates)

Styling: Basic CSS & HTML table

Middleware: body-parser

📂 Project Structure
.
├── views/
│ └── home.ejs # EJS template for UI
├── index.js # Express server & routes
├── package.json # Project dependencies
└── README.md # Project documentation

⚡ Installation & Setup

Clone the repository

git clone https://github.com/your-username/library-management-system.git
cd library-management-system

Install dependencies

npm install

Start the server

node index.js

Open in browser:

http://localhost:3000

🖼️ Screenshots
Books Table Add Book Form
![alt text](image.png)

🔮 Future Improvements

✅ Connect to a database (MongoDB / MySQL) for persistent storage

✅ Add user authentication (admin vs. normal user)

✅ Improve UI with Bootstrap / Tailwind CSS

✅ Add search & filter for books

👨‍💻 Author
-dhivagar-dev
