# MedTrack Pro - Complete Medical Stock Management System

A comprehensive medical stock tracking prototype featuring three interconnected portals: Manufacturer, Purchaser, and Customer. Built with HTML, CSS, JavaScript, and designed for easy deployment and testing.

## 🌟 Features

### 🏭 Manufacturer Portal
- **Production Management**: Add and track medicine production
- **Batch Tracking**: Complete batch information and traceability
- **Distribution System**: Manage medicine distribution to purchasers
- **Raw Material Alerts**: Monitor inventory levels and get alerts
- **Order Tracking**: Track all incoming orders and their status
- **Admin Dashboard**: Comprehensive analytics and user management

### 🛒 Purchaser Portal
- **Authentication System**: Secure signup/login with role-based access
- **Stock Management**: Add medicines and manage inventory levels
- **Expiry Tracking**: Monitor medicines expiring within 14 days
- **Low Stock Alerts**: Automatic alerts for medicines with stock < 10
- **SMS Alert System**: Simulated SMS notifications for critical alerts
- **Admin Panel**: User management, audit logs, and system controls

### 👤 Customer Portal
- **Medicine Search**: Find medicines across all registered shops
- **Real-time Availability**: Check stock levels and prices
- **Shop Comparison**: Compare prices, discounts, and distances
- **Booking System**: Book medicines for pickup
- **Search History**: Track previous searches
- **Interactive Maps**: View shop locations (integration ready)

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code recommended)
- Git (for version control)
- GitHub account (for hosting)

### Installation Steps

1. **Download or Clone the Project**
   ```bash
   git clone https://github.com/yourusername/medtrack-pro.git
   cd medtrack-pro
   ```

2. **Open in VS Code**
   ```bash
   code .
   ```

3. **Start a Local Server**
   - Install Live Server extension in VS Code
   - Right-click on `index.html` and select "Open with Live Server"
   - Or use Python: `python -m http.server 8000`

4. **Access the Application**
   - Open your browser to `http://localhost:5500` (Live Server)
   - Or `http://localhost:8000` (Python server)

## 📁 Project Structure

```
medtrack-pro/
├── index.html                 # Landing page with role selection
├── manufacturer.html          # Manufacturer portal
├── purchaser.html            # Purchaser portal
├── customer.html             # Customer portal
├── medicine-details.html     # Dynamic medicine details page
├── styles/
│   ├── main.css             # Global styles
│   ├── manufacturer.css     # Manufacturer-specific styles
│   ├── purchaser.css        # Purchaser-specific styles
│   └── customer.css         # Customer-specific styles
├── js/
│   ├── main.js              # Landing page functionality
│   ├── manufacturer.js      # Manufacturer portal logic
│   ├── purchaser.js         # Purchaser portal logic
│   └── customer.js          # Customer portal logic
└── README.md                # This file
```

## 🎯 How to Use

### 1. Starting the Application
1. Open `index.html` in your browser
2. You'll see three panels: Manufacturer, Purchaser, and Customer
3. Click any panel to open that portal in a new tab

### 2. Manufacturer Portal
1. Click "🏭 Manufacturer" from the landing page
2. Navigate through different sections using the sidebar
3. Add medicines in the "Add Medicine" section
4. View production in the "View Production" section
5. Distribute medicines to purchasers
6. Monitor raw material levels and alerts

### 3. Purchaser Portal
1. Click "🛒 Purchaser" from the landing page
2. **First-time users**: Click "Sign Up" tab and create an account
3. **Existing users**: Use the login form
4. Manage your medicine inventory
5. Set up alerts for expiring medicines and low stock
6. Access admin features with credentials: `admin` / `admin123`

### 4. Customer Portal
1. Click "👤 Customer" from the landing page
2. No login required - start searching immediately
3. Enter exact medicine names in the search box
4. Compare prices and availability across shops
5. Book medicines for pickup
6. View search history and get help

## 🔧 Default Login Credentials

### Purchaser Portal
- **Regular User**: Create account via signup
- **Admin Access**: Username: `admin`, Password: `admin123`

### Manufacturer Portal
- **Admin Access**: Username: `admin`, Password: `admin123`

## 📊 Sample Data

The application comes with pre-loaded sample data:

### Sample Medicines
- Paracetamol 500mg (Tablet)
- Cough Syrup (Syrup) 
- Vitamin D3 (Capsule)

### Sample Shops
- MediCare Pharmacy
- Quick Drugs Store  
- Family Health Mart

## 🌐 GitHub Hosting

### Step 1: Create GitHub Repository
1. Go to [GitHub.com](https://github.com) and sign in
2. Click "New" to create a new repository
3. Name it `medtrack-pro` or your preferred name
4. Make it **Public** so others can view it
5. Click "Create repository"

### Step 2: Upload Your Code
```bash
# Initialize Git in your project folder
git init

# Add all files
git add .

# Commit your changes
git commit -m "Initial commit - MedTrack Pro prototype"

# Add GitHub as remote origin
git remote add origin https://github.com/yourusername/medtrack-pro.git

# Push to GitHub
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll to "Pages" section
4. Under "Source", select "Deploy from a branch"
5. Choose "main" branch and "/ (root)" folder
6. Click "Save"

### Step 4: Access Your Live Site
- Your site will be available at: `https://yourusername.github.io/medtrack-pro`
- It may take a few minutes to become active

## 🎨 Customization

### Changing Colors
Edit the CSS custom properties in `styles/main.css`:
```css
:root {
  --primary-color: #4f46e5;
  --secondary-color: #10b981;
  --accent-color: #f59e0b;
}
```

### Adding New Features
1. Add HTML structure to the appropriate page
2. Add styles in the corresponding CSS file
3. Add JavaScript functionality to handle interactions
4. Update localStorage for data persistence

### Modifying Sample Data
Edit the initialization functions in the JavaScript files:
- `manufacturer.js`: `loadDashboardData()`
- `purchaser.js`: `initializeSampleData()`
- `customer.js`: `loadShopsData()`

## 🔒 Security Features

- **Role-based Access Control**: Admin, Manager, Employee roles
- **Session Management**: Auto-logout after 15 minutes of inactivity
- **Audit Trail**: Complete logging of all user actions
- **Input Validation**: Client-side validation for all forms
- **Data Persistence**: Uses localStorage for data storage

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop computers (1200px+)
- Tablets (768px - 1024px)
- Mobile phones (320px - 768px)

## 🚀 Advanced Features

### SMS Alert System
- Simulated SMS notifications for expiring medicines
- Alerts sent to users and administrators
- Configurable alert thresholds

### Dynamic Medicine Pages
- Each medicine gets its own details page
- SEO-friendly URLs with medicine IDs
- Complete medicine information display

### Search and Filter
- Real-time search functionality
- Multiple filter options (type, price, stock, distance)
- Auto-suggestions and search history

### Admin Analytics
- User management and activity monitoring
- Audit logs with detailed action tracking
- System controls for data management

## 🐛 Troubleshooting

### Common Issues

1. **Blank page or not loading**
   - Ensure you're running a local server (not opening files directly)
   - Check browser console for JavaScript errors
   - Clear browser cache and localStorage

2. **Data not saving**
   - Check if localStorage is enabled in your browser
   - Ensure you're not in incognito/private mode
   - Try clearing localStorage and refreshing

3. **Styling issues**
   - Check if CSS files are loading correctly
   - Verify FontAwesome CDN is accessible
   - Test in different browsers

### Reset Application Data
To reset all data and start fresh:
```javascript
// Open browser console and run:
localStorage.clear();
location.reload();
```

## 📞 Support

For questions or issues:
1. Check this README file
2. Review the code comments in JavaScript files
3. Test in different browsers
4. Check browser developer tools for errors

## 🔄 Updates and Versions

### Current Version: 1.0.0
- Initial release with all three portals
- Complete authentication system
- Full CRUD operations for medicines
- Real-time search and booking system

### Planned Features
- Backend integration with Node.js/Express
- MySQL database connectivity
- Real SMS integration (Twilio)
- Google Maps integration
- Email notifications
- Advanced analytics dashboard

## 📄 License

This is a prototype/demo application for educational purposes. Feel free to use and modify as needed.

## 🎉 Conclusion

MedTrack Pro is a comprehensive medical stock management system that demonstrates modern web development practices with a focus on user experience, security, and functionality. The application is production-ready for demonstration purposes and can be easily extended with backend services and additional features.

Happy coding! 🚀