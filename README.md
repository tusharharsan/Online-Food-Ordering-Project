# Online Food Ordering Project 🍕

A full-stack web application for online food ordering built with Spring Boot backend and React.js frontend. This project provides a complete solution for customers to browse restaurants, view menus, place orders, and manage their profiles.

## 🌟 Features

### Customer Features
- **User Authentication**: Secure registration and login system
- **Restaurant Browsing**: View available restaurants with ratings and details
- **Menu Exploration**: Browse restaurant menus with food items and prices
- **Shopping Cart**: Add/remove items, manage quantities, and view total cost
- **Order Management**: Place orders and track order history
- **Profile Management**: Update personal information and manage addresses
- **Favorites**: Save favorite restaurants and dishes

### Admin Features
- **Restaurant Management**: Add, update, and manage restaurant information
- **Menu Management**: Create and modify food items and categories
- **Order Processing**: View and manage incoming orders
- **Ingredient Management**: Manage food ingredients and availability

## 🛠️ Tech Stack

### Backend (Spring Boot)
- **Java 17+**
- **Spring Boot 3.x**
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database operations
- **MySQL/PostgreSQL** - Database
- **Maven** - Dependency management

### Frontend (React.js)
- **React 18+**
- **Redux** - State management
- **Material-UI** - UI components
- **Tailwind CSS** - Styling
- **Axios** - HTTP client
- **React Router** - Navigation

## 📁 Project Structure

```
Online-Food-Ordering/
├── Online_Food_Ordering/          # Backend (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/FoodOrdering/
│   │   │   │   ├── Config/         # Security & Configuration
│   │   │   │   ├── Controller/     # REST Controllers
│   │   │   │   ├── Models/         # Entity classes
│   │   │   │   ├── Repository/     # Data repositories
│   │   │   │   ├── Request/        # Request DTOs
│   │   │   │   └── Dto/           # Data Transfer Objects
│   │   │   └── resources/
│   │   └── test/
│   └── pom.xml
└── onlinefoodordering_frontend/   # Frontend (React)
    ├── src/
    │   ├── Component/
    │   │   ├── Auth/              # Authentication components
    │   │   ├── Cart/              # Shopping cart
    │   │   ├── Home/              # Homepage
    │   │   ├── Restaurant/        # Restaurant components
    │   │   └── Profile/           # User profile
    │   ├── State/                 # Redux store & actions
    │   └── Theme/
    └── package.json
```

## 🚀 Getting Started

### Prerequisites
- Java 17 or higher
- Node.js 16+ and npm
- MySQL/PostgreSQL database
- Git

### Backend Setup (Spring Boot)

1. **Clone the repository**
   ```bash
   git clone https://github.com/tusharharsan/Online-Food-Ordering-Project.git
   cd Online-Food-Ordering-Project/Online_Food_Ordering
   ```

2. **Configure Database**
   - Create a MySQL/PostgreSQL database
   - Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/food_ordering_db
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

3. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```
   The backend will start on `http://localhost:8080`

### Frontend Setup (React)

1. **Navigate to frontend directory**
   ```bash
   cd ../onlinefoodordering_frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure API endpoint**
   - Update `src/Component/Config/api.js` with your backend URL

4. **Start the development server**
   ```bash
   npm start
   ```
   The frontend will start on `http://localhost:3000`

## 🔧 Configuration

### Backend Configuration
Key configuration files:
- `application.properties` - Database and server configuration
- Security configuration in `Config/` package

### Frontend Configuration
- `src/Component/Config/api.js` - API endpoints
- `tailwind.config.js` - Tailwind CSS configuration
- Redux store configuration in `src/State/store.js`

## 📱 API Endpoints

### Authentication
- `POST /auth/signup` - User registration
- `POST /auth/signin` - User login

### Restaurants
- `GET /api/restaurants` - Get all restaurants
- `GET /api/restaurants/{id}` - Get restaurant by ID
- `POST /api/admin/restaurants` - Create restaurant (Admin)

### Orders
- `POST /api/orders` - Place order
- `GET /api/orders/user` - Get user orders
- `PUT /api/admin/orders/{id}` - Update order status (Admin)

### Cart
- `POST /api/cart/add` - Add item to cart
- `GET /api/cart/user` - Get user's cart
- `DELETE /api/cart/item/{id}` - Remove item from cart

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Issues

If you encounter any issues or have suggestions, please create an issue on the GitHub repository.

## 📧 Contact

- **Developer**: Tushar Harsan
- **GitHub**: [@tusharharsan](https://github.com/tusharharsan)
- **Project Link**: [https://github.com/tusharharsan/Online-Food-Ordering-Project](https://github.com/tusharharsan/Online-Food-Ordering-Project)

## 🙏 Acknowledgments

- Spring Boot Documentation
- React.js Community
- Material-UI Team
- All contributors who helped with this project

---

**Made with ❤️ by Tushar Harsan**