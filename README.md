# TimeZone - Premium Watches E-commerce Website

A modern, responsive e-commerce website for premium watches built with HTML, CSS, and JavaScript.

## 🌟 Features

- **7 Complete Pages**: Home, About, Products, Contact, Login, Sign Up, Cart, Gallery
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox
- **Interactive Shopping Cart**: Add/remove items, quantity management, price calculations
- **Product Filtering**: Filter watches by category (Men's, Women's, Luxury)
- **Form Validation**: Complete validation for contact, login, and signup forms
- **Google Maps Integration**: Store location with interactive map
- **Product Gallery**: Lightbox gallery with navigation
- **Modern UI/UX**: Clean design with smooth animations and hover effects

## 🛠️ Technologies Used

- **HTML5**: Semantic markup with proper structure
- **CSS3**: Modern styling with Flexbox, Grid, and responsive design
- **JavaScript (ES6+)**: Interactive functionality and form validation
- **Google Maps API**: Store location integration

## 📁 Project Structure

```
watches-ecommerce/
├── html/
│   ├── index.html          # Home page
│   ├── about.html          # About us page
│   ├── products.html       # Product catalog
│   ├── contact.html        # Contact form with map
│   ├── login.html          # User login
│   ├── signup.html         # User registration
│   ├── cart.html           # Shopping cart
│   └── gallery.html        # Product gallery
├── css/
│   └── style.css           # Main stylesheet
├── js/
│   └── script.js           # All JavaScript functionality
├── images/                 # Product and hero images
├── video/                  # Promotional video content
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites
- Web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for testing)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/watches-ecommerce.git
   cd watches-ecommerce
   ```

2. **Open in browser**
   - Open `html/index.html` directly in your browser, or
   - Use a local server for better experience:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

3. **Navigate to the website**
   - Direct file: Open `html/index.html`
   - Local server: Visit `http://localhost:8000/html/index.html`

## 💻 Key Functionality

### Shopping Cart
- Add products to cart with real-time updates
- Modify quantities and remove items
- Calculate subtotal, tax, and total
- Promo code application
- Persistent cart storage using localStorage

### Product Catalog
- Filter products by category
- Detailed product information
- High-quality product images
- Responsive product grid layout

### Form Validation
- **Contact Form**: Name, email, subject, and message validation
- **Login Form**: Email and password validation
- **Signup Form**: Comprehensive validation with password requirements
- Real-time validation feedback
- Error message display

### Responsive Design
- Mobile-first approach
- Breakpoints for tablets and desktops
- Flexible grid layouts
- Touch-friendly navigation

## 🎨 Design Features

### CSS Layout Techniques
- **Flexbox**: Navigation, hero section, form layouts
- **CSS Grid**: Product grids, footer layout, cart items
- **Media Queries**: Responsive breakpoints for all screen sizes

### Interactive Elements
- Smooth hover animations
- Scroll-triggered animations
- Mobile hamburger menu
- Image lightbox gallery
- Countdown timer
- Password visibility toggle

### Color Scheme
- Primary: #2c3e50 (Dark blue-gray)
- Secondary: #e74c3c (Red accent)
- Background: #f8f9fa (Light gray)
- Text: #333 (Dark gray)

## 📱 Browser Compatibility

- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Customization

### Adding New Products
1. Add product images to the `images/` folder
2. Update the `products` object in `js/script.js`
3. Add product cards to `html/products.html`

### Styling Changes
- Modify colors in `css/style.css` (CSS custom properties recommended)
- Update typography by changing font families
- Adjust spacing using the utility classes

### Adding New Pages
1. Create new HTML file in `html/` folder
2. Include navigation and footer structure
3. Link CSS and JavaScript files
4. Update navigation menu in all pages

## 📈 Performance Optimizations

- Optimized images for web
- Minified CSS and JavaScript (production ready)
- Efficient DOM manipulation
- Lazy loading for images
- Compressed assets

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**TimeZone Development Team**
- Website: [TimeZone Watches](https://timezone-watches.com)
- Email: info@timezone.com

## 🙏 Acknowledgments

- Product images from professional watch photography
- Icons and design inspiration from modern e-commerce sites
- Google Maps for location services
- Modern web development best practices

---

**Built with ❤️ for watch enthusiasts worldwide**

