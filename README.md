# 🏦 NeoBank - Modern Digital Banking Application

A full-featured, responsive digital banking application with glassmorphism design, built with pure HTML, CSS, and JavaScript.

## ✨ Features

### 🔐 Authentication
- User registration with email verification
- Secure login system
- Password recovery
- Two-Factor Authentication (2FA)
- Email verification
- Device security checks

### 🏦 Dashboard
- Real-time balance display
- Multiple currency accounts (USD, EUR, BTC, ETH)
- Virtual bank card (Visa/MasterCard style)
- Card freeze/unfreeze functionality
- Recent transactions list
- Quick actions

### 💳 Payments & Transfers
- Send money to other users
- International transfers
- Card-to-card transfers
- Real-time fee calculation
- Transaction confirmations
- Transfer history
- Recent recipients

### 🪙 Crypto Features
- Bitcoin (BTC) wallet
- Ethereum (ETH) wallet
- Tether (USDT) wallet
- Live crypto prices
- Buy/Sell functionality
- Crypto price charts
- Portfolio tracking
- Transaction history

### 📊 Analytics & Insights
- Spending analytics
- Monthly reports
- Category-based expense tracking (Food, Shopping, Games, etc.)
- Interactive charts
- Transaction history with filters
- Spending trends

### ⚙️ Settings
- Profile editing
- Password management
- Security settings
- 2FA toggle
- Notification preferences
- Language selector (future-ready)
- Theme switcher (Dark/Light mode)
- Data management

### 🛡️ Admin Panel (Password Protected)
- Admin login with secret password (admin123)
- User management
- User balance manipulation
- Transaction viewing and reversal
- Platform statistics
- Demo data generation
- KYC status management
- Security monitoring

### 🎨 Design Features
- Glassmorphism with blur effects
- Neon accent colors
- Smooth animations and transitions
- Dark & Light mode
- Fully responsive design
- Mobile-friendly interface
- Clean fintech typography

## 🚀 Quick Start

### Option 1: Direct Browser Access
Simply open `index.html` in your web browser:
```
Double-click the index.html file or drag it into your browser
```

### Option 2: Local Server (Recommended)

#### Using Python 3:
```bash
cd NeoBank
python -m http.server 8000
# Open http://localhost:8000 in your browser
```

#### Using Python 2:
```bash
cd NeoBank
python -m SimpleHTTPServer 8000
# Open http://localhost:8000 in your browser
```

#### Using Node.js:
```bash
cd NeoBank
npx http-server -p 8000
# Open http://localhost:8000 in your browser
```

#### Using PHP:
```bash
cd NeoBank
php -S localhost:8000
# Open http://localhost:8000 in your browser
```

## 📝 Demo Credentials

### Regular User:
- **Email**: test@example.com
- **Password**: password123
- **Username**: john_doe

### Admin Panel:
- **Password**: admin123

## 📂 Project Structure

```
NeoBank/
├── index.html              # Main HTML file with all pages
├── css/
│   ├── styles.css          # Main styling + glassmorphism
│   └── animations.css       # Animation definitions
├── js/
│   ├── db.js               # Mock database & state management
│   ├── utils.js            # Utility functions
│   ├── auth.js             # Authentication module
│   ├── app.js              # Main app logic
│   └── admin.js            # Admin panel logic
├── server.js               # Node.js server
├── server.py               # Python server
└── README.md               # This file
```

## 🎯 Key Features Breakdown

### Authentication Flow
1. **Login/Signup** → **Email Verification** → **2FA (if enabled)** → **Dashboard**
2. All credentials are stored in localStorage for demo purposes
3. Session management with token-based system

### Transaction System
- **Fees**:
  - User to User: 0.5%
  - International: 2%
  - Card Transfer: 1%
  - Crypto Buy: 1%
  - Crypto Sell: 0.5%
- Real-time fee calculation
- Transaction confirmation modals
- Complete transaction history

### Crypto Trading
- Live price updates (simulated)
- Buy/Sell functionality
- Portfolio tracking
- Price change indicators
- Interactive charts

### Analytics
- Spending by category
- Monthly trends
- Transaction filtering
- Category breakdown with percentages
- Interactive visualizations

## 🎨 Design Highlights

### Glassmorphism
- Semi-transparent cards with blur effects
- Modern glass-like appearance
- Smooth gradients and shadows

### Color Scheme
- **Primary**: Indigo (#6366f1)
- **Secondary**: Rose (#ec4899)
- **Neon**: Cyan (#06b6d4), Purple (#a855f7)
- **Success**: Green (#10b981)
- **Warning**: Amber (#f59e0b)
- **Danger**: Red (#ef4444)

### Animations
- Smooth page transitions
- Card hover effects
- Button ripple effects
- Loading states
- Success/Error animations

## 🔧 Customization

### Adding New Users
Go to Admin Panel → Demo Data → "Add Demo User"

### Changing Admin Password
Edit `js/db.js` line ~39:
```javascript
adminPassword: 'your_new_password'
```

### Adjusting Transaction Fees
Edit the fee percentages in:
- `js/app.js` - updateTransferFees(), updateInternationalFees(), etc.
- `js/db.js` - transferMoney() function

### Modifying Crypto Prices
Edit `js/db.js` cryptoPrices object to change initial prices

## 📱 Responsive Design

The app is fully responsive and works on:
- Desktop computers (1920px+)
- Tablets (768px - 1200px)
- Mobile phones (320px - 767px)

## 🔒 Security Notes

⚠️ **This is a demo application. NOT for production use.**

- All data is stored in localStorage
- Passwords are stored in plain text
- No real encryption
- Admin password is visible in code
- Designed for demonstration purposes only

## 🎮 Demo Actions

### Things to Try:
1. **Login** with test@example.com / password123
2. **Create** a new account (signup)
3. **Send money** to other users
4. **Buy/Sell** cryptocurrency
5. **View** analytics and spending reports
6. **Toggle** dark mode (top right)
7. **Access** admin panel with password: admin123
8. **Add** demo users and transactions
9. **Freeze** your card
10. **Change** your profile settings

## 🎨 Theme Toggle
Click the moon/sun icon in the header to switch between:
- **Light Mode**: Clean white interface
- **Dark Mode**: Dark slate background with neon accents

## 💡 Technical Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **State Management**: localStorage + sessionStorage
- **Database**: Mock JSON objects in localStorage
- **Charts**: Canvas-based chart rendering
- **Icons**: Unicode symbols + Emojis
- **Responsive**: CSS Grid & Flexbox

## 🐛 Known Limitations

- Charts are simulated (Canvas-based)
- Crypto prices are static (not real-time)
- No backend API
- All data is cleared on browser cache clear
- 2FA is simulated (any 6-digit code works)
- QR codes are placeholder graphics

## 🚀 Future Enhancements

- Real API integration
- Actual cryptocurrency prices
- Real email notifications
- Biometric authentication
- Multiple language support
- Export transaction history (PDF/CSV)
- Advanced charting library (Chart.js)
- Real QR code generation
- Recurring payments
- Budget setting and tracking
- Investment portfolio
- Bill splitting features

## 📄 License

This is a demonstration project created for educational purposes.

## 👨‍💻 Author

Created as a modern fintech demo application.

---

**Enjoy exploring NeoBank! 🏦✨**

For more information or customization, feel free to explore the code!
