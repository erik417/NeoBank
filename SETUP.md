# 🚀 How to Run NeoBank Locally

## Quick Start (Easiest)

### Option 1: Direct Browser Opening
1. Navigate to the NeoBank folder
2. **Double-click** `launcher.html` 
3. This opens an interactive guide with launch button
4. Or directly double-click `index.html` to start the app

---

## Running with a Local Server (Recommended)

### Option A: Python 3 (Most Common)
```bash
# Open terminal/command prompt
cd C:\Users\er1ko\Desktop\NeoBank

# Start server on port 8000
python -m http.server 8000

# Or for Python 3.7+
python -m http.server 8000 --bind 127.0.0.1

# Open browser to http://localhost:8000
```

### Option B: Python 2 (Older Python)
```bash
cd C:\Users\er1ko\Desktop\NeoBank
python -m SimpleHTTPServer 8000
# Open http://localhost:8000
```

### Option C: Node.js with http-server
```bash
cd C:\Users\er1ko\Desktop\NeoBank
npx http-server -p 8000 -o
# Browser opens automatically at http://localhost:8000
```

### Option D: Node.js with built-in server
```bash
cd C:\Users\er1ko\Desktop\NeoBank
node server.js
# Open http://localhost:8000
```

### Option E: PHP (if installed)
```bash
cd C:\Users\er1ko\Desktop\NeoBank
php -S localhost:8000
# Open http://localhost:8000
```

### Option F: Windows Command Line
```batch
cd C:\Users\er1ko\Desktop\NeoBank
python -m http.server 8000
REM Open http://localhost:8000 in browser
```

---

## Installation Checklist

✅ All files included:
- ✓ index.html - Main application
- ✓ launcher.html - Quick start guide
- ✓ css/styles.css - Main styling
- ✓ css/animations.css - Animations
- ✓ js/app.js - App logic
- ✓ js/auth.js - Authentication
- ✓ js/db.js - Database/Storage
- ✓ js/utils.js - Utilities
- ✓ js/admin.js - Admin panel
- ✓ README.md - Full documentation

---

## Demo Credentials

### User Login
```
Email: test@example.com
Password: password123
```

### Admin Panel
```
Password: admin123
```

---

## Troubleshooting

### "Port already in use"
Change port number:
```bash
python -m http.server 9000
# Open http://localhost:9000
```

### "Python not found"
- Install Python from python.org
- Or use Node.js: `npx http-server`
- Or use PHP if installed

### Files load but no styling
- Make sure you're using http:// not file://
- Use a local server (not direct file opening)
- Clear browser cache (Ctrl+Shift+Delete)

### Data not saving
- Open Developer Tools (F12) → Application → localStorage
- Check if data is being stored
- Clear and refresh if needed

---

## Features to Test

1. **Authentication**
   - Try login/signup
   - Use demo credentials above

2. **Dashboard**
   - View balance
   - See accounts
   - Check transactions

3. **Transfers**
   - Send to john_doe user
   - View fees
   - Confirm transfer

4. **Crypto**
   - Buy/Sell crypto
   - View charts
   - Check portfolio

5. **Analytics**
   - View spending trends
   - Category breakdown
   - Transaction history

6. **Settings**
   - Edit profile
   - Change password
   - Toggle 2FA
   - Switch theme

7. **Admin Panel**
   - Login with admin123
   - Add users
   - View statistics
   - Add demo data

---

## Browser Compatibility

✅ Works on:
- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

---

## Performance Notes

- App runs entirely in browser
- Data stored in localStorage (5-10MB limit)
- No server-side operations
- Fast loading and responsiveness

---

## File Structure

```
NeoBank/
│
├── index.html              ← Main app (open this!)
├── launcher.html           ← Quick start guide
├── README.md               ← Full documentation
├── server.js               ← Node.js server
├── server.py               ← Python server
│
├── css/
│   ├── styles.css          ← All styling
│   └── animations.css       ← Animations
│
└── js/
    ├── db.js               ← Data storage
    ├── utils.js            ← Helper functions
    ├── auth.js             ← Login/signup
    ├── app.js              ← Main app
    └── admin.js            ← Admin panel
```

---

## Getting Help

1. Check README.md for full documentation
2. Open Developer Console (F12) to see errors
3. Check localStorage (F12 → Application → Storage)
4. Review code comments in js/ files

---

## Tips

💡 **Best Experience:**
- Use a local server (not direct file opening)
- Clear cache between tests
- Try both light and dark modes
- Test on mobile device if possible

⚡ **Keyboard Shortcuts:**
- `Ctrl+Shift+I` - Open Developer Tools
- `Ctrl+Shift+Delete` - Clear Cache
- `F12` - Toggle Dev Tools
- `F5` - Refresh page

---

**Ready to launch NeoBank? 🚀**

Double-click `launcher.html` or open `index.html` in your browser!
