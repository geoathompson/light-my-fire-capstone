# Light My Fire - Premium Candle E-commerce Store

**Capstone Project by [Your Name]**

A full-stack e-commerce application for premium handcrafted candles built with React, Node.js, Express, and MongoDB.

🔗 **GitHub Repository**: https://github.com/geoathompson/light-my-fire-capstone

## 🚀 Features

### Frontend
- **Modern React Application** with TypeScript
- **Responsive Design** with Tailwind CSS
- **Product Catalog** with search, filtering, and sorting
- **Shopping Cart** with persistent storage
- **User Authentication** with JWT
- **Checkout Process** with Stripe integration
- **User Dashboard** with order history
- **Admin Panel** for product management

### Backend
- **RESTful API** with Express.js
- **MongoDB Database** with Mongoose ODM
- **JWT Authentication** with role-based access
- **Stripe Payment Integration**
- **Image Upload** with Cloudinary
- **Email Notifications** with Nodemailer
- **Input Validation** and error handling
- **Security Middleware** and CORS

## 🛠️ Tech Stack

### Frontend
- React 18 with TypeScript
- Vite for build tooling
- Tailwind CSS for styling
- React Router for navigation
- Axios for API calls
- Lucide React for icons

### Backend
- Node.js with Express.js
- MongoDB with Mongoose
- JWT for authentication
- Stripe for payments
- Cloudinary for image storage
- Nodemailer for emails
- bcryptjs for password hashing

## 📁 Project Structure

```
light-my-fire/
├── capstone-frontend/          # React frontend application
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/             # Page components
│   │   ├── context/           # React context providers
│   │   ├── services/          # API service functions
│   │   ├── types/             # TypeScript type definitions
│   │   └── data/              # Static data and constants
│   ├── public/                # Static assets
│   └── package.json
│
├── capstone-backend/           # Node.js backend API
│   ├── models/                # MongoDB schemas
│   ├── routes/                # API route handlers
│   ├── middleware/            # Custom middleware
│   ├── controllers/           # Business logic
│   ├── utils/                 # Utility functions
│   └── package.json
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or Atlas)
- Stripe account for payments
- Cloudinary account for image uploads

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd capstone-backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Configuration:**
   ```bash
   cp .env.example .env
   ```
   
   Update the `.env` file with your configuration:
   ```env
   MONGODB_URI=mongodb://localhost:27017/lightmyfire
   JWT_SECRET=your_super_secret_jwt_key_here
   STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key_here
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

   The API will be available at `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd capstone-frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Configuration:**
   ```bash
   cp .env.example .env
   ```
   
   Update the `.env` file:
   ```env
   VITE_API_URL=http://localhost:5000/api
   VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:5173`

## 📊 Database Schema

### Users Collection
- User authentication and profile information
- Role-based access control (user/admin)
- Address and preference storage

### Products Collection
- Product catalog with categories
- Inventory management
- Reviews and ratings system
- SEO optimization fields

### Orders Collection
- Complete order information
- Payment and shipping details
- Order status tracking
- Customer and internal notes

### Cart Collection
- User shopping cart persistence
- Product quantity management
- Automatic total calculations

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user
- `POST /api/auth/logout` - User logout

### Products
- `GET /api/products` - Get all products (with filtering)
- `GET /api/products/featured` - Get featured products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Cart
- `GET /api/cart` - Get user cart
- `POST /api/cart/add` - Add item to cart
- `PUT /api/cart/update` - Update cart item
- `DELETE /api/cart/remove/:id` - Remove cart item
- `DELETE /api/cart/clear` - Clear cart

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get single order
- `PUT /api/orders/:id/status` - Update order status

## 🎨 Design Features

- **Warm Color Palette** - Amber, orange, and cream tones
- **Elegant Typography** - Clean, readable font hierarchy
- **Smooth Animations** - Micro-interactions and transitions
- **Mobile-First Design** - Responsive across all devices
- **Premium Feel** - Sophisticated UI with attention to detail

## 🔒 Security Features

- JWT token authentication
- Password hashing with bcrypt
- Input validation and sanitization
- CORS configuration
- Rate limiting (recommended for production)
- Environment variable protection

## 🚀 Deployment

### Frontend (Netlify/Vercel)
1. Build the application: `npm run build`
2. Deploy the `dist` folder to your hosting platform
3. Configure environment variables in your hosting dashboard

### Backend (Heroku/Railway/DigitalOcean)
1. Set up MongoDB Atlas for production database
2. Configure all environment variables
3. Deploy using your preferred platform
4. Set up domain and SSL certificate

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For support, email support@lightmyfire.com or create an issue in this repository.

---

**Light My Fire** - Illuminate Your Perfect Moments ✨