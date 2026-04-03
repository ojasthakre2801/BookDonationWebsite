# Book Donation Management Website

![Book Donation](https://img.shields.io/badge/Project-Book%20Donation%20Management-blue)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

## 📚 Project Description

**BookDonate** is a simple, elegant, and professional web application designed to facilitate book donations within a community. The platform allows users to register, donate books, and browse available donations in a clean, user-friendly interface.

The website promotes sustainable living, knowledge sharing, and community building by connecting book donors with readers who need them.

### Key Highlights
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Modern UI with smooth animations
- ✅ Real-time form validation
- ✅ RESTful API backend
- ✅ Persistent data storage (JSON files)
- ✅ Professional documentation
- ✅ XSS protection and input sanitization
- ✅ Multiple filtering options

---

## 🎯 Features

### 1. **User Registration Page**
- Clean registration form with validation
- Fields: Name, Email, Phone Number
- Real-time validation feedback
- Duplicate email prevention
- Success message on registration

### 2. **Book Donation Form**
- Comprehensive donation form
- Fields: Book Title, Author, Category, Condition, Description
- Standard book categories (13+ options)
- Condition states: New, Like New, Good, Fair, Used
- Optional description field
- Real-time input validation

### 3. **Book Listing/Browsing Page**
- Grid layout display of all donated books
- Book cards showing: Title, Author, Category, Condition
- Donor contact information
- Brand new/like new book indicators
- Responsive layout

### 4. **Advanced Filtering**
- Filter books by category
- Filter books by condition
- Combined filtering capability
- Clear filters option

### 5. **Navigation**
- Sticky navigation bar
- Active page indicator
- Quick links to all sections
- Mobile-responsive menu

### 6. **Footer**
- About section
- Quick links
- Contact information
- Copyright notice

### 7. **Form Validation**
- Client-side validation using JavaScript
- Real-time validation feedback
- Custom error messages
- Field highlighting on errors
- Server-side validation for security

### 8. **Success Messaging**
- Success notifications after submission
- Auto-dismissing messages
- Visual feedback for user actions

### 9. **Animations & Transitions**
- Hover effects on buttons and cards
- Smooth page transitions
- Card lift animations
- Button scale transforms
- Fade-in effects

---

## 💻 Tech Stack

### **Frontend**
- **HTML5** - Semantic markup and structure
- **CSS3** - Advanced styling, flexbox, grid, and animations
- **JavaScript (ES6+)** - Client-side validation and API communication
- **Responsive Design** - Mobile-first approach

### **Backend**
- **Node.js** - JavaScript runtime
- **Express.js v4.18.2** - Web framework
- **body-parser** - Request body parsing
- **cors** - Cross-Origin Resource Sharing

### **Database**
- **JSON Files** - Simple, beginner-friendly data storage
- users.json - Stores registered user information
- books.json - Stores book donation records

### **Development**
- **NPM** - Package management
- **ES6 Modules** - Code organization

---

## 📁 Project Structure

```
Book Website/
│
├── public/                          # Frontend files
│   ├── index.html                   # Home page
│   ├── register.html                # User registration page
│   ├── donate.html                  # Book donation form
│   ├── books.html                   # Books listing page
│   │
│   ├── css/
│   │   └── style.css                # Main stylesheet (500+ lines)
│   │
│   └── js/
│       ├── script.js                # Main application logic
│       └── validation.js            # Form validation module
│
├── server/
│   └── server.js                    # Express.js backend server
│
├── data/                            # Data storage
│   ├── users.json                   # Registered users
│   └── books.json                   # Donated books
│
├── package.json                     # Project dependencies and scripts
└── README.md                        # Project documentation
```

---

## 🔄 Working Explanation - Data Flow

### **Registration Flow**
```
User fills form → Validation (Client) → API POST /api/register 
→ Validation (Server) → Store in users.json → Success Message
```

### **Book Donation Flow**
```
User fills form → Validation (Client) → API POST /api/donate 
→ Validation (Server) → Store in books.json → Success Message
```

### **Book Browsing Flow**
```
Page Load → API GET /api/books → Fetch all books → Display in grid 
→ User filters → Client-side filtering → Display filtered books
```

### **Data Structure**

**User Object (users.json):**
```json
{
  "id": "1234567890",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1-555-0123",
  "registeredAt": "2026-03-28T10:30:00.000Z"
}
```

**Book Object (books.json):**
```json
{
  "id": "1234567891",
  "donorName": "Jane Smith",
  "donorEmail": "jane@example.com",
  "bookTitle": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "category": "Fiction",
  "condition": "Like New",
  "description": "Excellent condition, only read once",
  "donatedAt": "2026-03-28T11:45:00.000Z"
}
```

---

## 🚀 Setup Instructions

### **Prerequisites**
- Node.js (v14 or higher) - [Download](https://nodejs.org/)
- npm (comes with Node.js)
- A code editor (VS Code recommended)
- Modern web browser

### **Step 1: Install Dependencies**
```bash
# Navigate to project directory
cd "Book Website"

# Install required packages
npm install
```

This will install:
- express (web framework)
- body-parser (request parsing)
- cors (cross-origin support)

### **Step 2: Start the Server**
```bash
# Run the development server
npm start
```

You should see:
```
╔════════════════════════════════════════════════╗
║   Book Donation Management System              ║
║   Server running at http://localhost:3000      ║
║   Frontend: http://localhost:3000              ║
║   Data stored in: ./data/ folder               ║
╚════════════════════════════════════════════════╝
```

### **Step 3: Access the Application**
1. Open your web browser
2. Navigate to: **http://localhost:3000**
3. You should see the home page

---

## 📖 How to Run the Project

### **Running Locally**

1. **Terminal/Command Prompt:**
   ```bash
   cd "Book Website"
   npm start
   ```

2. **Browser:**
   - Open http://localhost:3000

3. **Test the Application:**
   - Register a new user
   - Donate a book
   - View all donations
   - Use filters

### **Stopping the Server**
- Press `Ctrl + C` in the terminal

### **Accessing the Application**
- **Home Page**: http://localhost:3000
- **Register**: http://localhost:3000/register.html
- **Donate Book**: http://localhost:3000/donate.html
- **View Books**: http://localhost:3000/books.html

---

## 🔌 API Endpoints

### **User Registration**
```
POST /api/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1-555-0123"
}

Response (201):
{
  "message": "User registered successfully",
  "user": {
    "id": "1234567890",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+1-555-0123",
    "registeredAt": "2026-03-28T10:30:00.000Z"
  }
}
```

### **Book Donation**
```
POST /api/donate
Content-Type: application/json

{
  "donorName": "Jane Smith",
  "donorEmail": "jane@example.com",
  "bookTitle": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "category": "Fiction",
  "condition": "Like New",
  "description": "Excellent condition"
}

Response (201):
{
  "message": "Book donated successfully",
  "book": { ... book object ... }
}
```

### **Get All Books**
```
GET /api/books

Response (200):
[
  {
    "id": "1234567891",
    "donorName": "Jane Smith",
    "donorEmail": "jane@example.com",
    "bookTitle": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "category": "Fiction",
    "condition": "Like New",
    "description": "Excellent condition",
    "donatedAt": "2026-03-28T11:45:00.000Z"
  },
  ...
]
```

### **Get Specific Book**
```
GET /api/books/:id

Response (200): Book object
```

### **Get Statistics**
```
GET /api/stats

Response (200):
{
  "totalUsers": 10,
  "totalBooks": 25,
  "categories": 12,
  "conditions": ["New", "Like New", "Good", "Fair", "Used"]
}
```

---

## 🔒 Security Features

- ✅ **Input Sanitization**: All user inputs are sanitized and limited to 500 characters
- ✅ **Email Validation**: Server-side validation prevents duplicate emails
- ✅ **CORS Protection**: Configured to accept requests from localhost
- ✅ **Error Handling**: Try-catch blocks and proper error responses
- ✅ **Data Validation**: Both client and server-side validation
- ✅ **XSS Prevention**: HTML escaping for displayed content

---

## 📸 Screenshots

### Home Page
Dashboard with call-to-action buttons, features section, statistics, and navigation.

### Registration Page
Clean registration form with validation feedback and success messages.

### Book Donation Form
Comprehensive form with categories, conditions, and description field.

### Books Listing Page
Grid layout with filtering options and book details.

### Mobile View
Fully responsive layout optimized for mobile devices.

---

## 🎨 Design Features

### **Color Scheme**
- **Primary Color**: #6366f1 (Indigo)
- **Secondary Color**: #a78bfa (Violet)
- **Accent Color**: #ec4899 (Pink)
- **Light Background**: #f8f7ff (Soft purple)
- **Text Dark**: #1f2937 (Dark gray)

### **Typography**
- **Font Family**: Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- **Sizes**: Responsive with media queries
- **Weights**: 400, 500, 600, bold

### **Animations**
- Hover effects on buttons (translateY, shadow)
- Card lift animations on hover
- Fade-in transitions
- Smooth page transitions

### **Responsive Breakpoints**
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: 320px - 767px

---

## 🐛 Troubleshooting

### **Server Won't Start**
```
Error: Cannot find module 'express'
Solution: Run npm install
```

### **Can't Connect to Server**
```
Error: Failed to fetch
Solution: 
1. Ensure server is running (npm start)
2. Check if port 3000 is available
3. Try http://localhost:3000 instead of 127.0.0.1:3000
```

### **Forms Not Submitting**
```
Solution: 
1. Check browser console for errors (F12)
2. Ensure server is running
3. Check validation messages
4. Verify form field names match API expectations
```

### **Books Not Loading**
```
Solution:
1. Ensure server is running
2. Add a book first through the donation form
3. Check browser console for API errors
4. Verify books.json exists in data folder
```

---

## 🚀 Future Improvements

- [ ] User authentication and login system
- [ ] User profile pages
- [ ] Book search functionality
- [ ] Advanced sorting options
- [ ] User dashboard
- [ ] Email notifications
- [ ] Database upgrade (MongoDB/PostgreSQL)
- [ ] Admin panel for management
- [ ] Book request/reservation system
- [ ] User ratings and reviews
- [ ] Image upload for books
- [ ] Wishlist/favorites feature
- [ ] Social sharing options
- [ ] Analytics and reporting
- [ ] Mobile app (React Native/Flutter)
- [ ] PWA support (offline functionality)
- [ ] Real-time notifications (WebSocket)
- [ ] Export data functionality

---

## 📝 Code Quality Standards

- ✅ Clean, commented code
- ✅ Consistent naming conventions
- ✅ Modular JavaScript functions
- ✅ Separation of concerns (HTML, CSS, JS)
- ✅ DRY principles (Don't Repeat Yourself)
- ✅ Proper error handling
- ✅ Input validation and sanitization
- ✅ Following ES6+ best practices

---

## 📄 File Descriptions

### **HTML Files**
- `index.html` - Home page with hero section, features, and call-to-action
- `register.html` - User registration form
- `donate.html` - Book donation form with all categories
- `books.html` - Books listing page with filtering

### **CSS**
- `style.css` - Complete styling (~500 lines) with animations and responsive design

### **JavaScript**
- `validation.js` - Client-side form validation with real-time feedback
- `script.js` - Main app logic, API calls, and event handlers

### **Backend**
- `server.js` - Express server with API endpoints and data management

### **Data**
- `users.json` - Stores registered users
- `books.json` - Stores donated books

---

## 👨‍💻 Development Tips

1. **Enable Console Logging**: Open browser DevTools (F12) to see logs
2. **Use Postman**: Test API endpoints independently
3. **Check Network Tab**: Debug API requests and responses
4. **Mobile Testing**: Use browser DevTools device emulation
5. **Performance**: Check Lighthouse for performance tips

---

## 📞 Support

If you encounter any issues:
1. Check the Troubleshooting section
2. Review browser console (F12)
3. Verify all dependencies are installed
4. Ensure server is running on port 3000
5. Check data folder permissions

---

## 📜 License

This project is licensed under the MIT License - see LICENSE file for details.

---

## 🙏 Acknowledgments

- Created as a beginner-friendly full-stack project
- Follows web development best practices
- Designed for educational purposes
- Community book donation initiative

---

## 📞 Contact & Feedback

**Email**: info@bookdonate.com  
**Phone**: +1 (555) 123-4567

---

**Happy Reading and Happy Donating! 📚✨**

*Last Updated: March 28, 2026*
