# SkyBlog - A Modern Blog Platform

A beautiful, full-featured blog application built with Node.js, Express, EJS templating, and MySQL. SkyBlog provides a modern, responsive interface for creating, managing, and sharing blog posts with a complete commenting system.

## 🌟 Features

### Core Functionality
- **User Authentication** - Secure registration and login system with bcrypt password hashing
- **Blog Management** - Create, read, update, and delete blog posts
- **Rich Text Editor** - Built-in WYSIWYG editor with formatting tools
- **Image Upload** - Drag-and-drop image upload with automatic resizing
- **Category System** - Organize posts by categories (Technology, Design, Startup, etc.)
- **Comment System** - Full commenting system with nested replies
- **Session Management** - Secure session handling with Express sessions
- **Responsive Design** - Mobile-first design with Tailwind CSS

### User Experience
- **Modern UI** - Beautiful gradient backgrounds and glassmorphism effects
- **Real-time Features** - Auto-save drafts, live preview, character counters
- **SEO Optimized** - Meta descriptions, URL slugs, and structured data
- **Social Features** - Like, bookmark, and share functionality
- **Search & Filter** - Category filtering and search capabilities

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MySQL (v5.7 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Tammarong/Blogs-App-CRUD-EJS.git
   cd Blogs-App-CRUD-EJS
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   DB_HOST=localhost
   DB_USER=your_mysql_username
   DB_PASSWORD=your_mysql_password
   DB_NAME=your_database_name
   DB_PORT=3306
   PORT=3000
   SESSION_SECRET=your_session_secret_key
   ```

4. **Database Setup**
   Create a MySQL database and run the following SQL to set up the required tables:

   ```sql
   CREATE DATABASE your_database_name;
   USE your_database_name;

   -- Users table
   CREATE TABLE username (
       iduser INT AUTO_INCREMENT PRIMARY KEY,
       first_name VARCHAR(50) NOT NULL,
       last_name VARCHAR(50) NOT NULL,
       email VARCHAR(100) UNIQUE NOT NULL,
       password VARCHAR(255) NOT NULL,
       authen TINYINT DEFAULT 1
   );

   -- Categories table
   CREATE TABLE category (
       idcategory INT AUTO_INCREMENT PRIMARY KEY,
       category_title VARCHAR(50) NOT NULL
   );

   -- Blog posts table
   CREATE TABLE blog (
       idblog INT AUTO_INCREMENT PRIMARY KEY,
       blog_title VARCHAR(200) NOT NULL,
       blog_detail TEXT NOT NULL,
       blog_imgae VARCHAR(255),
       blog_author VARCHAR(100),
       blog_datetime DATETIME DEFAULT CURRENT_TIMESTAMP,
       idcategory INT,
       blog_tag VARCHAR(255),
       iduser INT,
       FOREIGN KEY (idcategory) REFERENCES category(idcategory),
       FOREIGN KEY (iduser) REFERENCES username(iduser)
   );

   -- Comments table
   CREATE TABLE comment (
       idcomment INT AUTO_INCREMENT PRIMARY KEY,
       idblog INT,
       comment_name VARCHAR(100) NOT NULL,
       comment_email VARCHAR(100) NOT NULL,
       comment_website VARCHAR(255),
       comment_msg TEXT NOT NULL,
       FOREIGN KEY (idblog) REFERENCES blog(idblog)
   );

   -- Replies table
   CREATE TABLE reply (
       idreply INT AUTO_INCREMENT PRIMARY KEY,
       idcomment INT,
       reply_name VARCHAR(100) NOT NULL,
       reply_email VARCHAR(100) NOT NULL,
       reply_msg TEXT NOT NULL,
       FOREIGN KEY (idcomment) REFERENCES comment(idcomment)
   );

   -- Insert default categories
   INSERT INTO category (idcategory, category_title) VALUES
   (1, 'Technology'),
   (2, 'Design'),
   (3, 'Startup'),
   (4, 'Lifestyle'),
   (5, 'Tools'),
   (6, 'Mobile'),
   (7, 'Tips');
   ```

5. **Start the application**
   ```bash
   npm start
   ```

6. **Access the application**
   Open your browser and navigate to `http://localhost:3000`

## 📁 Project Structure

```
blogs-app/
├── routes/
│   ├── auth.js          # Authentication routes (login, register, logout)
│   └── blogs.js         # Blog management routes (CRUD, comments)
├── views/
│   ├── index.ejs        # Homepage with blog listings
│   ├── login.ejs        # Login page
│   ├── register.ejs      # Registration page
│   ├── post_blog.ejs    # Blog creation/editing interface
│   └── read_blog.ejs    # Individual blog post view
├── uploads/             # Image uploads directory
├── db.js               # Database connection configuration
├── server.js           # Main application server
├── package.json        # Dependencies and scripts
└── README.md          # This file
```

## 🛠️ Technology Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MySQL2** - MySQL database driver
- **bcrypt** - Password hashing
- **express-session** - Session management
- **multer** - File upload handling
- **dotenv** - Environment variable management

### Frontend
- **EJS** - Embedded JavaScript templating
- **Tailwind CSS** - Utility-first CSS framework
- **Vanilla JavaScript** - Client-side functionality
- **Responsive Design** - Mobile-first approach

## 🔧 API Endpoints

### Authentication
- `GET /login` - Login page
- `POST /login` - User login
- `GET /register` - Registration page
- `POST /register` - User registration
- `GET /logout` - User logout

### Blog Management
- `GET /` - Homepage with blog listings
- `GET /blogs` - Blog management page
- `GET /post` - Blog creation page
- `POST /post` - Create new blog post
- `GET /read/:id` - View individual blog post
- `POST /upload-image` - Upload blog images

### Comments
- `POST /blogs/comment` - Add comment to blog post
- `POST /blogs/reply` - Reply to comment

## 🎨 Features in Detail

### Rich Text Editor
- **Formatting Tools** - Bold, italic, underline, headings
- **Lists** - Bulleted and numbered lists
- **Links** - Easy link insertion
- **Quotes** - Blockquote formatting
- **Auto-save** - Drafts saved automatically every 30 seconds
- **Live Preview** - Real-time preview of formatted content

### Image Management
- **Drag & Drop** - Easy image upload interface
- **File Validation** - Only image files allowed (PNG, JPG, GIF, WebP)
- **Size Limits** - 5MB maximum file size
- **Automatic Processing** - Images optimized and stored securely

### User Experience
- **Responsive Design** - Works on all device sizes
- **Loading States** - Visual feedback for all actions
- **Error Handling** - User-friendly error messages
- **Form Validation** - Client and server-side validation
- **Session Persistence** - Users stay logged in across sessions

## 🔒 Security Features

- **Password Hashing** - bcrypt with salt rounds
- **Session Security** - Secure session configuration
- **Input Validation** - XSS and injection protection
- **File Upload Security** - Type and size validation
- **SQL Injection Prevention** - Parameterized queries

## 🚀 Deployment

### Environment Variables
Make sure to set the following environment variables in production:

```env
NODE_ENV=production
DB_HOST=your_production_db_host
DB_USER=your_production_db_user
DB_PASSWORD=your_production_db_password
DB_NAME=your_production_db_name
SESSION_SECRET=your_secure_session_secret
```

### Production Considerations
- Use a process manager like PM2
- Set up reverse proxy with Nginx
- Configure SSL certificates
- Set up database backups
- Monitor application logs

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/Tammarong/Blogs-App-CRUD-EJS/issues) page
2. Create a new issue with detailed information
3. Include error messages and steps to reproduce

## 🎯 Roadmap

### Planned Features
- [ ] User profiles and avatars
- [ ] Advanced search functionality
- [ ] Email notifications
- [ ] Social media integration
- [ ] Admin dashboard
- [ ] Blog post analytics
- [ ] Multi-language support
- [ ] API documentation

### Performance Improvements
- [ ] Database query optimization
- [ ] Image compression and CDN
- [ ] Caching implementation
- [ ] Lazy loading for images
- [ ] Progressive Web App features

## 🙏 Acknowledgments

- **Tailwind CSS** for the beautiful UI framework
- **Express.js** team for the robust web framework
- **MySQL** community for the reliable database system
- **Node.js** ecosystem for the amazing packages

---

**SkyBlog** - Where stories come to life ✨

Built with ❤️ using Node.js, Express, and modern web technologies.
