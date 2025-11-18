# Social Media Application

<div align="center">
  <img src="https://i2.wp.com/allhtaccess.info/wp-content/uploads/2018/03/programming.gif?fit=1281%2C716&ssl=1" alt="Social Media App Banner" width="600"/>

  <p align="center">
    <strong>A Modern Full-Stack Social Media Platform</strong>
  </p>

  <p align="center">
    Built with React, Spring Boot, and modern web technologies
  </p>
</div>

---

## 📋 Overview

A comprehensive social media application that enables users to connect, share posts, send messages, and interact with a vibrant community. This project demonstrates a full-stack implementation with a React frontend and Spring Boot backend, featuring real-time messaging, user authentication, and a responsive UI.

## ✨ Features

- **User Authentication & Authorization** - Secure login and registration system
- **Post Management** - Create, read, update, and delete posts with rich media support
- **Real-time Messaging** - Chat with other users in real-time using WebSocket
- **User Profiles** - Customizable user profiles with personal information
- **Social Interactions** - Like, comment, and share posts
- **Reels** - Short-form video content similar to Instagram Reels
- **User Discovery** - Search and discover new users to connect with
- **Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Dark Theme** - Eye-friendly dark mode support

## 🛠️ Tech Stack

### Frontend
- **React** 18.2.0 - UI library
- **Material-UI** (MUI) - Component library
- **Redux** - State management
- **React Router** - Navigation and routing
- **TailwindCSS** - Utility-first CSS framework
- **Formik & Yup** - Form handling and validation
- **Axios** - HTTP client
- **SockJS & STOMP** - WebSocket for real-time messaging

### Backend
- **Spring Boot** 3.2.0 - Java framework
- **Java** 17 - Programming language
- **Maven** - Dependency management
- **Lombok** - Boilerplate code reduction

## 📁 Project Structure

```
social-media-app/
├── backend/                 # Spring Boot backend
│   ├── src/
│   │   └── main/
│   │       ├── java/       # Java source files
│   │       └── resources/  # Application properties
│   └── pom.xml            # Maven configuration
├── src/                    # React frontend
│   ├── components/        # Reusable components
│   │   ├── CreatePostModal/
│   │   ├── HomeRight/
│   │   ├── MiddlePart/
│   │   ├── PopularUserCard/
│   │   ├── Post/
│   │   ├── Reels/
│   │   ├── SearchUser/
│   │   ├── SearchUserChat/
│   │   └── Sidebar/
│   ├── pages/             # Page components
│   │   ├── Authentication/
│   │   ├── Home/
│   │   ├── Message/
│   │   └── Profile/
│   └── Theme/             # Theme configuration
├── public/                # Public assets
└── package.json          # npm dependencies
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **Java JDK** 17 or higher
- **Maven** 3.6+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/ketsar28/social-media-app.git
   cd social-media-app
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   cd backend
   ./mvnw clean install
   ```

### Running the Application

#### Frontend
```bash
# From the root directory
npm start
```
The React app will run on `http://localhost:3000`

#### Backend
```bash
# From the backend directory
./mvnw spring-boot:run
```
The Spring Boot server will run on `http://localhost:8080`

### Build for Production

#### Frontend
```bash
npm run build
```
Creates an optimized production build in the `build/` directory.

#### Backend
```bash
cd backend
./mvnw clean package
```
Creates a JAR file in the `target/` directory.

## 🧪 Testing

```bash
# Run frontend tests
npm test

# Run backend tests
cd backend
./mvnw test
```

## 📦 Dependencies

### Frontend Key Dependencies
- `@mui/material` - Material Design components
- `react-redux` - Redux React bindings
- `react-router-dom` - Routing library
- `axios` - Promise-based HTTP client
- `formik` - Form library
- `yup` - Schema validation
- `sockjs-client` & `stompjs` - WebSocket implementation

### Backend Key Dependencies
- `spring-boot-starter-web` - Spring MVC and REST
- `spring-boot-devtools` - Development tools
- `lombok` - Code generation

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📝 License & Copyright

Copyright © 2024 **Ketsar Ali**. All rights reserved.

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Ketsar Ali**
Full Stack Developer | Java, PHP, JavaScript, Spring Boot, React, C#

### 🌐 Connect with Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-ketsar28-181717?style=for-the-badge&logo=github)](https://github.com/ketsar28/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ketsar_Ali-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ketsarali/)
[![Instagram](https://img.shields.io/badge/Instagram-ketsar.aaw-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/ketsar.aaw/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-ketsar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/ketsar)
[![Streamlit](https://img.shields.io/badge/Streamlit-ketsar28-FF4B4B?style=for-the-badge&logo=streamlit)](https://share.streamlit.io/user/ketsar28)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact_Me-25D366?style=for-the-badge&logo=whatsapp)](https://api.whatsapp.com/send/?phone=6285155343380&text=Hello%20Ketsar!)

</div>

---

### 💼 Skills & Technologies

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width="50" height="50"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg" alt="PHP" width="50" height="50"/>
  <img src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/javascript/javascript.png" alt="JavaScript" width="50" height="50"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="React" width="50" height="50"/>
  <img src="https://www.vectorlogo.zone/logos/springio/springio-icon.svg" alt="Spring Boot" width="50" height="50"/>
  <img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" alt="Tailwind CSS" width="50" height="50"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="Node.js" width="50" height="50"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" width="50" height="50"/>
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="MongoDB" width="50" height="50"/>
  <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="50" height="50"/>
</p>

---

<div align="center">
  <p>⭐ Star this repository if you find it helpful!</p>
  <p>Made with ❤️ by Ketsar Ali</p>
</div>
