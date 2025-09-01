# Light My Fire - Deployment Guide

## 🚀 GitHub Repository Setup

This project is ready for deployment to GitHub at: `https://github.com/geoathompson`

## 📁 Project Structure

```
light-my-fire-capstone/
├── capstone-frontend/          # React TypeScript frontend
├── capstone-backend/           # Node.js Express backend
├── README.md                   # Project documentation
├── DEPLOYMENT.md              # This deployment guide
└── .gitignore                 # Git ignore rules
```

## 🛠️ Local Development Setup

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas)
- Git

### Backend Setup
1. Navigate to backend directory:
   ```bash
   cd capstone-backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment file:
   ```bash
   cp .env.example .env
   ```

4. Configure your `.env` file with:
   - MongoDB connection string
   - JWT secret key
   - Stripe API keys
   - Other required environment variables

5. Start the backend server:
   ```bash
   npm run dev
   ```

### Frontend Setup
1. Navigate to frontend directory:
   ```bash
   cd capstone-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create environment file:
   ```bash
   cp .env.example .env
   ```

4. Configure your `.env` file with:
   - Backend API URL
   - Stripe publishable key

5. Start the frontend development server:
   ```bash
   npm run dev
   ```

## 🌐 Production Deployment

### Backend Deployment (Railway/Heroku/DigitalOcean)
1. Set up MongoDB Atlas for production database
2. Configure all environment variables in your hosting platform
3. Deploy the `capstone-backend` directory
4. Ensure your production API URL is accessible

### Frontend Deployment (Netlify/Vercel)
1. Build the frontend:
   ```bash
   cd capstone-frontend
   npm run build
   ```
2. Deploy the `dist` folder to your hosting platform
3. Configure environment variables in your hosting dashboard
4. Set up custom domain if desired

## 🔧 Environment Variables

### Backend (.env)
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
STRIPE_SECRET_KEY=your_stripe_secret_key
FRONTEND_URL=your_frontend_url
PORT=5000
NODE_ENV=production
```

### Frontend (.env)
```env
VITE_API_URL=your_backend_api_url
VITE_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

## 📊 Features Implemented

### ✅ Core E-commerce Features
- Product catalog with search and filtering
- Shopping cart functionality
- User authentication and registration
- Order management system
- Admin panel for product management

### ✅ Technical Features
- RESTful API with Express.js
- MongoDB database with Mongoose ODM
- JWT authentication with role-based access
- Stripe payment integration ready
- Responsive design with Tailwind CSS
- TypeScript for type safety

### ✅ Security Features
- Password hashing with bcrypt
- Input validation and sanitization
- CORS configuration
- Environment variable protection
- JWT token management

## 🎯 Capstone Project Requirements Met

- ✅ Full-stack web application
- ✅ Frontend with React and modern UI
- ✅ Backend API with database integration
- ✅ User authentication system
- ✅ CRUD operations for all entities
- ✅ Professional code structure
- ✅ Responsive design
- ✅ Production-ready deployment setup

## 📝 Next Steps for GitHub

1. Initialize Git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Light My Fire candle e-commerce store"
   ```

2. Add GitHub remote:
   ```bash
   git remote add origin https://github.com/geoathompson/light-my-fire-capstone.git
   ```

3. Push to GitHub:
   ```bash
   git branch -M main
   git push -u origin main
   ```

## 🏆 Project Highlights

This Light My Fire candle e-commerce store demonstrates:
- Modern full-stack development practices
- Professional UI/UX design
- Secure authentication and authorization
- Scalable database design
- Production-ready deployment configuration
- Clean, maintainable code structure

Perfect for a capstone project submission! 🎓