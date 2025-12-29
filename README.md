# MERN Stack Blogging Platform

A full-featured blogging platform built with the MERN stack (MongoDB, Express.js, React, Node.js) featuring user authentication, content management, and social features.

## 🚀 Features

- **User Authentication**: Secure login and registration system
- **Blog Management**: Create, edit, and delete blog posts
- **Content Editor**: Rich text editor for creating engaging content
- **User Dashboard**: Personal dashboard for managing content
- **Social Features**: Connect with other users and build your network
- **Events Management**: Create and manage events
- **Journal**: Personal journaling functionality
- **Library**: Resource management system
- **Admin Panel**: Administrative controls and user management
- **Responsive Design**: Mobile-friendly interface built with Tailwind CSS

## 🛠️ Tech Stack

**Frontend:**
- React 18 with Vite
- Tailwind CSS for styling
- Context API for state management
- React Router for navigation

**Backend:**
- Node.js with Express.js
- MongoDB with Mongoose
- JWT for authentication
- Email functionality with nodemailer

## 📁 Project Structure

```
Blogging-Platform-New/
├── src/                    # Frontend React application
│   ├── components/         # Reusable UI components
│   ├── pages/             # Page components
│   ├── contexts/          # React Context providers
│   └── hooks/             # Custom React hooks
├── backend/               # Backend Node.js application
│   ├── controllers/       # Route controllers
│   ├── models/           # MongoDB models
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   └── utils/            # Utility functions
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/blogging-platform.git
cd blogging-platform
```

2. Install frontend dependencies:
```bash
npm install
```

3. Install backend dependencies:
```bash
cd backend
npm install
```

4. Set up environment variables:
Create a `.env` file in the backend directory with:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email
EMAIL_PASS=your_email_password
```

5. Start the development servers:

Backend (from backend directory):
```bash
npm start
```

Frontend (from root directory):
```bash
npm run dev
```

6. Open your browser and navigate to `http://localhost:5173`

## 🔧 Available Scripts

### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

### Backend
- `npm start` - Start the server
- `npm run dev` - Start with nodemon for development

## 📝 Features Overview

### User Management
- User registration and login
- Profile management
- Password reset functionality

### Content Management
- Create and edit blog posts
- Rich text editor
- Image upload support
- Categories and tags

### Social Features
- User connections
- Follow/unfollow functionality
- Activity feeds

### Dashboard
- Personal dashboard
- Analytics and insights
- Content management

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Contact

Your Name - your.email@example.com

Project Link: [https://github.com/YOUR_USERNAME/blogging-platform](https://github.com/YOUR_USERNAME/blogging-platform)
