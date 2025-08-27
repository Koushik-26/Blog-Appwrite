# 📝 Blog Appwrite

A full-stack **Blogging Platform** built with **React, Redux, Appwrite, and Tailwind CSS**.  
This project allows users to create, edit, and delete blog posts with authentication & secure data management powered by Appwrite.

---

## ✨ Features
- 🔐 **Authentication** (Sign up, Login, Logout)  
- 📰 **CRUD Operations** for blog posts (Create, Read, Update, Delete)  
- 🎨 **Responsive UI** with Tailwind CSS  
- ⚡ **Protected Routes** with React Router  
- 🗄 **Appwrite Integration** for database & authentication  
- 🛡 **Role-based Access** (only post authors can edit/delete their content)  

---

## 🛠 Tech Stack
- **Frontend**: React, Redux Toolkit, React Router, Tailwind CSS  
- **Backend**: Appwrite (Self-hosted or Cloud)  
- **State Management**: Redux Toolkit  
- **Deployment**: Vercel / Netlify (Frontend), Appwrite Cloud (Backend)  

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Koushik-26/Blog-Appwrite.git
cd Blog-Appwrite
npm install

Configure Appwrite

Create a new Appwrite Project

Set up:

Authentication (Email/Password)

Database & Collections for blog posts

Copy your Project ID, Database ID, and Collection ID

Update .env file with:


VITE_APPWRITE_URL=your-appwrite-endpoint
VITE_APPWRITE_PROJECT_ID=your-project-id
VITE_APPWRITE_DATABASE_ID=your-database-id
VITE_APPWRITE_COLLECTION_ID=your-collection-id

npm run dev
