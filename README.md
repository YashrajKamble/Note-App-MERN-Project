# MERN Stack Note Taking Application

A full-stack note-taking application built with the MERN (MongoDB, Express.js, React, Node.js) stack. This application allows users to create, read, update, and delete notes with additional features like pinning notes, adding tags, and organizing content.

## 🚀 Features

- **User Authentication**
  - Secure registration and login
  - JWT-based authentication
  - Protected routes

- **Note Management**
  - Create, edit, and delete notes
  - Rich text formatting support
  - Pin important notes
  - Add tags to notes for better organization
  - Search functionality
  - Responsive design for all devices

- **User Experience**
  - Clean and intuitive interface
  - Real-time updates
  - Toast notifications
  - Loading states for better UX

## 🛠️ Tech Stack

### Frontend
- **React.js** - Frontend library
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **React Icons** - Icon library
- **Moment.js** - Date/time manipulation
- **Vite** - Build tool and development server

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JSON Web Tokens (JWT)** - Authentication
- **CORS** - Cross-origin resource sharing

## 📦 Project Structure

```
Note App MERN/
├── backend/               # Backend server
│   ├── modals/           # MongoDB models
│   │   ├── note.model.js # Note schema
│   │   └── user.model.js # User schema
│   ├── index.js          # Main server file
│   └── package.json      # Backend dependencies
└── frontend/             # Frontend React app
    └── notes-app/
        ├── public/       # Static files
        └── src/          # React source code
            ├── components/# Reusable components
            ├── pages/    # Page components
            ├── App.jsx   # Main App component
            └── main.jsx  # Entry point
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB Atlas account or local MongoDB instance

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Note-App-MERN
   ```

2. **Set up the backend**
   ```bash
   cd backend
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the backend directory with the following variables:
   ```
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   PORT=5000
   ```

4. **Set up the frontend**
   ```bash
   cd ../frontend/notes-app
   npm install
   ```

5. **Start the development servers**
   - In the backend directory:
     ```bash
     npm start
     ```
   - In the frontend directory:
     ```bash
     npm run dev
     ```

6. **Access the application**
   Open [http://localhost:5173](http://localhost:5173) in your browser.

## 🔧 API Endpoints

### Authentication
- `POST /create-account` - Register a new user
- `POST /login` - User login
- `GET /get-user` - Get current user details

### Notes
- `POST /add-note` - Create a new note
- `GET /get-all-notes` - Get all notes for the authenticated user
- `GET /get-note/:noteId` - Get a specific note
- `PUT /edit-note/:noteId` - Update a note
- `DELETE /delete-note/:noteId` - Delete a note
- `PUT /update-note-pinned/:noteId` - Toggle pin status of a note

## 📝 Database Schema

### User
```javascript
{
  fullName: String,
  email: String,
  password: String,
  createOn: Date
}
```

### Note
```javascript
{
  title: String,
  content: String,
  tags: [String],
  isPinned: Boolean,
  userId: String,
  createOn: Date
}
```

<!-- ## 🧪 Testing

To run tests (if available):
```bash
# In backend directory
npm test
``` -->

## 🚀 Deployment

### Backend Deployment
1. Create a MongoDB Atlas cluster and get the connection string
2. Configure environment variables in your hosting platform
3. Deploy to a Node.js hosting service (e.g., Heroku, Render, Railway)

### Frontend Deployment
1. Build the production version:
   ```bash
   npm run build
   ```
2. Deploy the `dist` folder to a static hosting service (e.g., Vercel, Netlify, GitHub Pages)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<!-- ## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. -->

## 🙏 Acknowledgments

- Built with the MERN stack
- Inspired by modern note-taking applications
- Thanks to all open-source contributors and libraries used in this project
