# 🎬 VidFlow — Full Stack MERN Application

A modern full-stack video sharing and management platform built with **TypeScript React (frontend)** and **Node.js Express (backend)**.  
Implements **authentication, protected routes**, and a structured backend with MongoDB models.

---

## 🧱 Tech Stack

### 🖥️ **Frontend**
Built using modern web technologies for speed, scalability, and developer experience.

- ⚛️ **React (TypeScript)**
- 🎨 **TailwindCSS** + **shadcn/ui**
- 🧭 **React Router DOM**
- 🔄 **Axios** (API handling)
- 🧠 **Zustand** (state management)
- 🧰 **Zod** (form validation)
- 🔐 Authentication implemented (OAuth planned for future)

> 💡 You can logout from the **bottom-left profile menu**.

**Run frontend:**
```bash
npm run dev


--------------------------------------

# 🎯 VidFlow – Backend
---

## 🧩 Tech Stack

**Core:**
- Node.js  
- Express.js  
- MongoDB (via Mongoose)  
- Zod (validation)  

**Security & Utilities:**
- bcrypt (password hashing)  
- jsonwebtoken (JWT authentication)  
- cookie-parser (for handling cookies)

---

## ⚙️ Features

- ✅ User authentication (register, login, logout)
- ✅ Secure password encryption
- ✅ Access & Refresh Token system with cookies
- ✅ Input validation using **Zod**
- ✅ MongoDB database with Mongoose models
- ⚙️ Ready for future API and OAuth expansion

---


---

## 🔐 Environment Variables

Create a `.env` file in the root of your **backend** directory and add the following:

```env
MONGO_URI=mongodb+srv://masenko2023:18april2005mongo@cluster0.hvzfu.mongodb.net/vidflow?retryWrites=true&w=majority&appName=Cluster0
FRONTEND_URL=http://localhost:5173
PORT=5000
ACCESS_TOKEN_SECRET=dev_access_secret_3f2b1e9c2a7f4d6e8a0b
REFRESH_TOKEN_SECRET=dev_refresh_secret_8d5f1a3c4b7e9f2a0d6c
ACCESS_TOKEN_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d


note run your front end on 5173
