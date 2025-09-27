# Bank Dashboard - React Frontend

A modern React frontend for the Mock Bank API from Day 9. This dashboard provides a clean interface for users to manage their bank accounts, view balances, and make transfers.

## Features

- 🔐 **Secure Authentication** - JWT token-based authentication with automatic refresh
- 💳 **Account Management** - View all accounts with balances and account details
- 💸 **Money Transfers** - Transfer funds between accounts with validation
- 🎨 **Modern UI** - Clean, responsive design built with Tailwind CSS
- 🔄 **Real-time Updates** - Automatic token refresh and error handling
- 📱 **Mobile Responsive** - Works seamlessly on all device sizes

## Tech Stack

- **React 18** - Modern React with hooks
- **React Router** - Client-side routing
- **Axios** - HTTP client with interceptors
- **Tailwind CSS** - Utility-first CSS framework
- **Context API** - State management for authentication

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Mock Bank API running on `http://localhost:3000`

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Web-Dashboard-for-Project-9-s-Bank-API
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set environment variables** (optional)
   Create a `.env` file in the root directory:
   ```env
   REACT_APP_API_URL=http://localhost:3000/api
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000` (or the port shown in terminal)

## API Integration

The frontend expects the following API endpoints:

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Token refresh
- `GET /api/auth/verify` - Token verification

### Accounts
- `GET /api/accounts` - Get user accounts
- `GET /api/accounts/:id` - Get specific account

### Transactions
- `POST /api/transactions/transfer` - Make a transfer

## Project Structure

```
src/
├── components/          # React components
│   ├── Dashboard.js     # Main dashboard view
│   ├── Login.js         # Login form
│   ├── Navbar.js        # Navigation bar
│   ├── ProtectedRoute.js # Route protection
│   └── Transfer.js      # Transfer form
├── contexts/            # React contexts
│   └── AuthContext.js   # Authentication context
├── services/            # API services
│   └── apiService.js    # Axios configuration
├── App.js              # Main app component
├── index.js            # Entry point
└── index.css           # Global styles
```

## Features in Detail

### Authentication
- Secure JWT token storage in localStorage
- Automatic token refresh on API calls
- Protected routes that redirect to login
- Clean logout functionality

### Dashboard
- Displays all user accounts in card format
- Shows account balances in USD currency format
- Account type badges (Checking, Savings, Credit)
- Quick access to transfer functionality

### Transfer Form
- Dropdown selection for source and destination accounts
- Amount input with currency formatting
- Optional description field
- Form validation and error handling
- Success confirmation with auto-redirect

### Error Handling
- Network error handling
- Token expiration handling
- Form validation errors
- User-friendly error messages

## Styling

The application uses Tailwind CSS for styling with a custom color palette:
- Primary colors: Blue theme
- Bank-specific colors: Light blue accents
- Responsive grid layouts
- Hover effects and transitions
- Loading states and animations

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.
