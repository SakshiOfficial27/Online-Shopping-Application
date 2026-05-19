# 🛒 Online Shopping Application

<div align="center">


**A full-featured Java-based Online Shopping Web Application built with JSP, Servlets, JDBC, and MySQL.**

</div>

---

## 📌 Project Overview

The **Online Shopping Application** is a Java web-based e-commerce platform that allows users to browse products, manage a cart, place orders, and track their shopping activity — all through a clean web interface powered by **JSP & Servlets**.

The project follows a **JSP-based Model 1 architecture** where JSP pages handle both the UI rendering and business logic, keeping the application simple and beginner-friendly.

> 🛍️ *Browse. Add. Buy. Repeat.*

---

## ✨ Features

| Feature | Description |
|---|---|
| 👤 **User Registration & Login** | Secure account creation and authentication |
| 🔐 **Session Management** | Maintains logged-in user sessions |
| 🛍️ **Product Listing** | Browse all available products |
| 🔎 **Product Search** | Search products by name or category |
| 🛒 **Add to Cart** | Add products and manage quantities |
| ➕ **Update Cart** | Modify item quantities in cart |
| ❌ **Remove from Cart** | Remove unwanted items |
| 💳 **Place Orders** | Checkout and place orders securely |
| 📦 **Order Management** | View order history and status |
| 🗄️ **MySQL Integration** | Full database-backed data persistence |
| 📱 **Responsive UI** | User-friendly web interface |

---

## 🛠️ Technologies Used

| Layer | Technology |
|---|---|
| **Frontend** | HTML, CSS, JSP |
| **Backend** | Java, Servlets, JDBC |
| **Database** | MySQL |
| **Server** | Apache Tomcat |
| **Architecture** | JSP Model 1 |

---

## 📂 Project Structure

```
ONLINE-SHOPPING-PROJECT/
├── src/
│   └── main/
│       ├── java/
│       │   └── project/
│       │       └── ConnectionProvider.java
│       └── webapp/
│           ├── admin/
│           ├── css/
│           ├── META-INF/
│           ├── table/
│           ├── WEB-INF/
│           ├── about.jsp
│           ├── addChangeAddress.jsp
│           ├── addChangeAddressAction.jsp
│           ├── addressPaymentForOrder.jsp
│           ├── addressPaymentForOrderAction.jsp
│           ├── addToCartAction.jsp
│           ├── bill.jsp
│           ├── changeDetails.jsp
│           ├── changeDetailsHeader.jsp
│           ├── changeMobileNumber.jsp
│           ├── changeMobileNumberAction.jsp
│           ├── changePassword.jsp
│           ├── changePasswordAction.jsp
│           ├── changeSecurityQuestion.jsp
│           ├── changeSecurityQuestionAction.jsp
│           ├── continueShopping.jsp
│           ├── error.jsp
│           ├── footer.jsp
│           ├── forgotPassword.jsp
│           ├── forgotPasswordAction.jsp
│           ├── header.jsp
│           ├── home.jsp
│           ├── incDecQuantityAction.jsp
│           ├── login.jsp
│           ├── loginAction.jsp
│           ├── logout.jsp
│           ├── messageUs.jsp
│           ├── messageUsAction.jsp
│           ├── myCart.jsp
│           ├── myOrders.jsp
│           ├── removeFromCart.jsp
│           ├── searchHome.jsp
│           ├── signup.jsp
│           └── signupAction.jsp
├── .classpath
├── .gitignore
└── .project
```

---

## 🧩 Application Modules

### 👤 User Module
- Register new account
- Login / Logout
- Manage profile & personal details
- Change password & security question
- Update mobile number & address

### 🛍️ Product Module
- View all products
- Search products
- View product details

### 🛒 Cart Module
- Add items to cart
- Update product quantities
- Remove items from cart
- Continue shopping

### 📦 Order Module
- Place order with address & payment
- Generate order bill
- View order history

### 🛡️ Admin Module
- Manage products
- View and handle orders
- User management

---

## 🗄️ Database Schema

```sql
CREATE DATABASE shopping_db;
```

| Table | Purpose |
|---|---|
| `users` | Stores user account details |
| `products` | Product catalog data |
| `cart` | User cart items |
| `orders` | Placed order records |
| `order_items` | Items within each order |
| `admin` | Admin user credentials |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/SakshiOfficial27/Online-Shopping-Application.git
```

### 2️⃣ Import Project

- Open **Eclipse** or **IntelliJ IDEA**
- Import as an existing **Java Web Project** (Dynamic Web Project)

### 3️⃣ Configure MySQL Database

```sql
CREATE DATABASE shopping_db;
```

Then import the provided SQL file:

```bash
mysql -u root -p shopping_db < shopping_db.sql
```

### 4️⃣ Configure JDBC Connection

Update database credentials in `ConnectionProvider.java`:

```java
Connection con = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/shopping_db",
    "root",
    "your_password"
);
```

### 5️⃣ Deploy on Apache Tomcat

- Configure **Tomcat Server** in your IDE
- Run the project
- Open your browser and visit:

```
http://localhost:8080/OnlineShoppingApplication
```

---

## 🔥 Key Concepts Used

### 🖥️ JSP-Based Architecture (Model 1)
- **View** → JSP pages render the UI
- **Action JSPs** → Handle form submissions and business logic (e.g. `loginAction.jsp`, `signupAction.jsp`)
- All logic is managed directly within JSP pages without separate Servlet controllers

### 🔗 JDBC Connectivity
Connects the Java application with the MySQL database using `DriverManager` and `ConnectionProvider.java`.

### 🔐 Session Management
Tracks and maintains logged-in user state securely across pages using `HttpSession`.

### 📋 CRUD Operations
Fully implemented Create, Read, Update, and Delete functionality across all modules.

---

## 🚀 Future Enhancements

- [ ] 💳 Online payment gateway integration (Razorpay / PayPal)
- [ ] 📧 Email notifications for orders and registration
- [ ] ❤️ Wishlist / saved items feature
- [ ] ⭐ Product reviews and ratings system
- [ ] 📱 Fully responsive mobile design
- [ ] ☁️ Cloud deployment (AWS / Azure / Railway)
- [ ] 🔐 JWT-based authentication
- [ ] 📊 Admin analytics dashboard

---

## 🧠 Learning Outcomes

Through this project, the following skills were developed:

- ✅ Java Web Development (JSP & JDBC)
- ✅ JSP Model 1 Architecture
- ✅ JDBC Connectivity with MySQL
- ✅ MySQL Database Design & Handling
- ✅ HTTP Session Tracking
- ✅ CRUD Operations in a Web App
- ✅ Apache Tomcat Server Configuration
- ✅ Web Application Deployment

---

## 👩‍💻 Developed By

**Sakshi Chavhan**

Java Developer | Android & React Native Enthusiast | Passionate about Full Stack Development

LinkedIn: https://www.linkedin.com/in/sakshi40765/ 
GitHub: https://github.com/SakshiOfficial27 
Email: chavhansakshi14@gmail.com


---

## 📄 License

This project is developed for **educational and learning purposes**.

---

<div align="center">
  <i>⭐ If you found this project useful, please give it a star on GitHub!</i><br><br>
  <b>🛒 Happy Shopping! 💻</b>
</div>
