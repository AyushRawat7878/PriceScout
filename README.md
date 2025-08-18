# PriceScout Website with MongoDB Authentication

A modern e-commerce website with user authentication, built with HTML, TailwindCSS, Node.js, Express, and MongoDB.

## Features

- 🎨 **Modern UI/UX** - Beautiful design with TailwindCSS
- 🔐 **User Authentication** - Register, Login, and Logout functionality
- 📱 **Responsive Design** - Works on all devices
- 🚀 **Real-time Animations** - AOS (Animate On Scroll) integration
- 🛒 **Shopping Cart** - Ready for e-commerce functionality
- 🗄️ **MongoDB Database** - Secure user data storage
- 🔒 **JWT Authentication** - Secure token-based authentication
- ✅ **Form Validation** - Client and server-side validation

## Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account (free tier available)
- npm or yarn package manager

## Setup Instructions

### 1. Clone/Download the Project
Make sure all files are in your project directory.

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure MongoDB
1. Go to [MongoDB Atlas](https://www.mongodb.com/atlas)
2. Create a free account and cluster
3. Get your connection string
4. Update `config.env` file with your MongoDB URI:

```env
MONGODB_URI=mongodb+srv://your_username:your_password@your_cluster.mongodb.net/pricescout?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_here_make_it_long_and_random
PORT=3000
NODE_ENV=development
```

**Important:** Replace the placeholder values with your actual MongoDB credentials and generate a strong JWT secret.

### 4. Start the Server
```bash
# Development mode (with auto-restart)
npm run dev

# Production mode
npm start
```

### 5. Access Your Website
Open your browser and go to: `http://localhost:3000`

## Project Structure

```
main project/
├── Homepage.html          # Main homepage with authentication
├── about.html            # About page
├── contact.html          # Contact page
├── privacy-policy.html   # Privacy policy page
├── more.html            # More features page
├── server.js            # Express server
├── package.json         # Dependencies
├── config.env           # Environment variables
├── models/
│   └── User.js         # MongoDB User model
├── routes/
│   └── auth.js         # Authentication routes
└── README.md           # This file
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user (protected)

### Static Pages
- `GET /` - Homepage
- `GET /about` - About page
- `GET /contact` - Contact page
- `GET /privacy-policy` - Privacy policy
- `GET /more` - More features

## User Authentication Flow

1. **Registration**: Users can create accounts with name, email, and password
2. **Login**: Users authenticate with email and password
3. **JWT Token**: Successful login returns a JWT token
4. **Protected Routes**: Token is used for authenticated requests
5. **Logout**: Token is removed from localStorage

## Security Features

- 🔐 **Password Hashing** - bcryptjs with salt rounds
- 🎫 **JWT Tokens** - Secure authentication tokens
- ✅ **Input Validation** - Server-side validation with express-validator
- 🛡️ **CORS Protection** - Cross-origin resource sharing
- 🔒 **Environment Variables** - Secure configuration management

## Customization

### Styling
- Modify TailwindCSS classes in HTML files
- Update color schemes in the CSS variables
- Customize animations and transitions

### Database
- Add new fields to the User model in `models/User.js`
- Create additional models for products, orders, etc.
- Implement new API endpoints

### Frontend
- Add new pages by creating HTML files
- Update navigation in the header
- Modify authentication forms and validation

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Check your connection string in `config.env`
   - Ensure your IP is whitelisted in MongoDB Atlas
   - Verify username and password

2. **Port Already in Use**
   - Change the PORT in `config.env`
   - Kill existing processes on port 3000

3. **Module Not Found**
   - Run `npm install` to install dependencies
   - Check if all files are in the correct directories

4. **Authentication Not Working**
   - Check browser console for errors
   - Verify server is running
   - Check MongoDB connection

### Getting Help

- Check the browser console (F12) for JavaScript errors
- Check the terminal for server errors
- Verify all files are in the correct locations
- Ensure MongoDB Atlas is accessible

## Deployment

### Local Development
- Use `npm run dev` for development with auto-restart
- Access via `http://localhost:3000`

### Production Deployment
- Set `NODE_ENV=production` in environment
- Use `npm start` to run the server
- Consider using PM2 or similar process manager
- Set up proper MongoDB production cluster

## Contributing

1. Fork the project
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Check the troubleshooting section
- Review the code comments
- Ensure all dependencies are installed
- Verify MongoDB connection

---

**Happy Coding! 🚀**
