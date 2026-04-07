# Quran School Management System - Deployment Guide

A comprehensive school management system for Quran schools with student tracking, teacher management, and reporting capabilities.

## 🚀 Quick Start

### Local Development

#### Frontend
```bash
npm install
npm run dev
# Open http://localhost:5173
```

#### Backend
```bash
cd server
npm install
npm run dev
# Server runs on http://localhost:5000
```

### Deployment to Internet

Follow the step-by-step guides:
- **Backend**: See [server/DEPLOYMENT.md](./server/DEPLOYMENT.md)
- **Frontend**: See [DEPLOYMENT_FRONTEND.md](./DEPLOYMENT_FRONTEND.md)

## 📋 Project Structure

```
├── src/
│   ├── components/          # React components
│   ├── context/            # Global state management
│   ├── pages/              # Page components
│   ├── services/           # API client
│   ├── App.jsx
│   ├── main.jsx
│   └── *.css               # Component styles
├── server/                 # Node.js backend
│   ├── routes/            # API endpoints
│   ├── models/            # Database schemas
│   ├── index.js           # Express app
│   ├── package.json
│   └── vercel.json        # Vercel config
├── public/                # Static assets
├── package.json
├── vite.config.js
├── vercel.json           # Frontend Vercel config
├── README.md
├── DEPLOYMENT.md
└── DEPLOYMENT_FRONTEND.md
```

## 🔧 Technology Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool
- **Context API** - State management
- **Lucide React** - Icons
- **CSS3** - Styling with Glass Morphism effects
- **RTL Support** - Arabic language support

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **CORS** - Cross-origin resource sharing

### Hosting
- **Vercel** - Frontend & Backend deployment
- **MongoDB Atlas** - Cloud database

## ✨ Features

### Authentication
- Login system with role-based access
- Two roles: Admin and Teacher
- Secure credential validation

### Dashboard
- Personalized statistics
- Role-based information display
- Quick access to main features

### Student Management
- Complete CRUD operations
- Search and filter students
- Sort by multiple criteria
- Category classification
- Tracking data maintenance
- Responsive mobile view

### Teacher Management
- Teacher information management
- Teacher assignment to categories

### Reports & Tracking
- Student progress tracking
- Attendance monitoring
- Memorization progress
- Report generation

### Responsive Design
- Desktop view with sidebar navigation
- Tablet optimization
- Mobile-first components
- Hidden sidebar on small screens

## 🔐 Security Features

- Password-protected login
- Role-based access control (RBAC)
- CORS configuration for API security
- Environment variable protection
- MongoDB Atlas network access control

## 📊 Data Models

### User
- username (unique)
- password (encrypted recommended)
- name
- role (admin/teacher)
- category

### Student
- name
- email
- phone
- dateOfBirth
- category
- level
- joinDate
- attendancePercentage
- memorizedSurah
- currentSurah
- notes
- registrationDate

## 🌐 API Endpoints

### Users
- `POST /api/users/login` - Authenticate user
- `GET /api/users` - Get all users
- `POST /api/users` - Create user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Students
- `GET /api/students` - Get all students
- `GET /api/students/category/:category` - Filter by category
- `POST /api/students` - Create student
- `PUT /api/students/:id` - Update student
- `DELETE /api/students/:id` - Delete specific student
- `DELETE /api/students` - Delete all students

### Health
- `GET /api/health` - Check backend status

## 🔄 Development Workflow

### Making Changes
1. Make code changes locally
2. Test on `localhost:5173` (frontend) and `localhost:5000` (backend)
3. Commit to GitHub
4. Vercel automatically deploys on push

### Running Tests
```bash
# Frontend
npm run build  # Test production build
npm run lint   # Check code quality

# Backend (optional)
npm test       # If tests are configured
```

## 🚨 Troubleshooting

### API Connection Issues
1. Check backend is running (health endpoint)
2. Verify `VITE_API_URL` environment variable
3. Check CORS configuration in backend
4. Review browser console for specific errors

### Database Connection Issues
1. Verify MongoDB Atlas credentials
2. Check IP whitelist in MongoDB Atlas
3. Verify connection string format
4. Check network connectivity

### Deployment Failures
1. Check Vercel build logs
2. Verify environment variables are set
3. Check for missing dependencies
4. Review error messages in Vercel dashboard

## 📚 Additional Resources

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Express Documentation](https://expressjs.com)
- [MongoDB Documentation](https://docs.mongodb.com)
- [Vercel Documentation](https://vercel.com/docs)

## 📝 Environment Variables

### Frontend (.env)
```
VITE_API_URL=http://localhost:5000/api  # Development
```

### Backend (server/.env)
```
PORT=5000
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/DB
CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173
NODE_ENV=development
```

### Production Environment Variables

**Frontend (Vercel)**
- `VITE_API_URL`: Your deployed backend URL

**Backend (Vercel)**
- `MONGODB_URI`: MongoDB Atlas connection string
- `CLIENT_URL`: Your deployed frontend URL
- `FRONTEND_URL`: Your deployed frontend URL
- `NODE_ENV`: production

## 🤝 Contributing

1. Create a new branch for features
2. Make changes and test locally
3. Push to GitHub
4. Create pull request
5. Verify deployment preview

## 📱 Mobile Support

The application is fully responsive with:
- Mobile-first design approach
- Touch-friendly interface
- Optimized navigation for small screens
- Collapsible sidebar on mobile
- Card-based layout for data display

## 🎯 Next Steps

1. **Setup Development Environment**
   - Install dependencies
   - Run local servers
   - Verify everything works

2. **Prepare for Deployment**
   - Create GitHub repository
   - Setup MongoDB Atlas
   - Create Vercel account

3. **Deploy Backend**
   - Follow server/DEPLOYMENT.md
   - Set environment variables
   - Test API endpoints

4. **Deploy Frontend**
   - Follow DEPLOYMENT_FRONTEND.md
   - Configure API URL
   - Verify production build

5. **Monitor & Maintain**
   - Check Vercel analytics
   - Monitor database performance
   - Keep dependencies updated

## ⚙️ Quick Commands

```bash
# Frontend Development
npm install          # Install dependencies
npm run dev          # Start dev server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Check code quality

# Backend Development
cd server
npm install          # Install dependencies
npm run dev          # Start dev server with hot reload
npm start            # Start production server

# Deployment
vercel              # Deploy frontend (CLI)
vercel --prod       # Deploy to production
```

## 📞 Support

For issues and questions:
- Check troubleshooting section
- Review error logs in browser console
- Check Vercel deployment logs
- Review MongoDB Atlas connection logs

---

**Last Updated**: January 2024
**Version**: 1.0.0
