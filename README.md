Evangadi Forum — Frontend

A full-stack question-and-answer platform where users can create accounts, ask questions, explore discussions, and share answers.

This repository contains the frontend application built with React. It communicates with a separate Node.js and Express.js backend.

🚀 Features

- User registration and login.
- User authentication using JWT.
- Browse available questions.
- Ask new questions.
- View individual question details.
- Submit answers to questions.
- Navigate between application pages.

🛠️ Technologies

- React
- JavaScript
- React Router
- Axios
- Tailwind CSS
- Vite

📁 Project Structure

src/
├── pages/
│   ├── ask.jsx
│   ├── detail.jsx
│   ├── home.jsx
│   ├── login.jsx
│   ├── register.jsx
│   ├── navbar.jsx
│   └── layout.jsx
├── App.jsx
├── AppContext.jsx
├── axiosInstance.jsx
└── main.jsx

⚙️ Getting Started

Prerequisites

- Node.js
- npm
- Evangadi Forum backend running locally

Installation

1. Clone the repository:

git clone https://github.com/Awel-dev/Evangadi-forum-frontend.git

2. Navigate to the project:

cd Evangadi-forum-frontend

3. Install dependencies:

npm install

4. Start the development server:

npm run dev

5. Open the local URL provided by Vite in your browser.

🔗 Backend

This frontend requires the backend API to be running.

"View Evangadi Forum Backend" (https://github.com/Awel-dev/evangadi-forum-backend)

The frontend currently connects to:

http://localhost:5500/api

👨‍💻 Author

Awel Suda

- GitHub: "@Awel-dev" (https://github.com/Awel-dev)
- Email: awelsuda278@gmail.com

---

Built to practice full-stack web development and create a platform for sharing knowledge through questions and answers.
