<div align="center">

<h1>⚡ Coding Platform</h1>

<p>
  <strong>Ek full-stack online coding platform jahan users coding problems solve kar sakte hain, solutions submit kar sakte hain, aur real-time feedback pa sakte hain.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/github/stars/Divyanshkau/Coding-Platform?style=social" />
  <img src="https://img.shields.io/github/forks/Divyanshkau/Coding-Platform?style=social" />
  <img src="https://img.shields.io/github/issues/Divyanshkau/Coding-Platform" />
  <img src="https://img.shields.io/github/license/Divyanshkau/Coding-Platform" />
</p>

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [Author](#-author)
- [License](#-license)

---

## 🧠 About the Project

**Coding Platform** ek web-based competitive programming platform hai jahan developers apni coding skills test kar sakte hain. Yeh platform LeetCode aur HackerRank jaisi popular platforms se inspired hai.

**Kya khas hai is platform mein?**

- 🧩 Curated set of DSA problems — Easy, Medium, Hard
- ⚡ Real-time code execution in the browser
- 🏆 User dashboard with progress tracking
- 🔐 Secure JWT-based authentication

> *"Practice makes perfect — code everyday, grow everyday."*

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 Authentication | Secure Register/Login with JWT tokens |
| 📚 Problem Library | Multiple DSA problems with difficulty levels |
| 💻 Code Editor | In-browser code editor with syntax highlighting |
| ▶️ Code Execution | Submit code and get instant results |
| ✅ Test Cases | Problems with hidden & visible test cases |
| 📊 User Dashboard | Track solved problems and submission history |
| 📱 Responsive UI | Works on both desktop and mobile |

---

## 🛠️ Tech Stack

### Frontend
- **React.js** — UI library
- **JavaScript (ES6+)** — Core language
- **CSS / Tailwind** — Styling
- **Axios** — API calls

### Backend
- **Node.js** — Runtime environment
- **Express.js** — Web framework
- **MongoDB** — Database
- **Mongoose** — ODM for MongoDB
- **JWT** — Authentication
- **bcrypt** — Password hashing

---

## 📁 Project Structure

```
Coding-Platform/
│
├── 📂 frontend/                  # React.js Application
│   ├── public/
│   └── src/
│       ├── components/           # Reusable UI components
│       ├── pages/                # Route-level pages
│       ├── context/              # React Context / State
│       ├── utils/                # Helper functions
│       ├── App.js
│       └── index.js
│
├── 📂 backend/                   # Node.js + Express Server
│   ├── config/                   # DB config
│   ├── controllers/              # Business logic
│   ├── models/                   # Mongoose schemas
│   ├── routes/                   # API routes
│   ├── middleware/               # Auth middleware
│   └── server.js                 # Entry point
│
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Getting Started

### ✅ Prerequisites

Pehle yeh install karo:

- [Node.js](https://nodejs.org/) v16+
- [npm](https://www.npmjs.com/) ya [yarn](https://yarnpkg.com/)
- [MongoDB](https://www.mongodb.com/) (local ya Atlas)
- [Git](https://git-scm.com/)

---

### 📥 Step 1 — Repository Clone Karo

```bash
git clone https://github.com/Divyanshkau/Coding-Platform.git
cd Coding-Platform
```

---

### 🔧 Step 2 — Backend Setup

```bash
cd backend
npm install
```

`backend/` folder mein `.env` file banao (dekho [Environment Variables](#-environment-variables))

```bash
npm start
# Server chalega: http://localhost:5000
```

---

### 🎨 Step 3 — Frontend Setup

```bash
cd ../frontend
npm install
npm start
# App khulega: http://localhost:3000
```

---

## 🔑 Environment Variables

`backend/.env` file mein yeh variables add karo:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/coding-platform

# Authentication
JWT_SECRET=apna_koi_strong_secret_key_yahan_likho
JWT_EXPIRE=7d
```

> ⚠️ **Note:** `.env` file kabhi bhi GitHub pe push mat karo. Yeh `.gitignore` mein already add honi chahiye.

---

## 🖼️ Screenshots

> *(Add screenshots here after deployment — `docs/screenshots/` folder mein rakh sakte ho)*

| Home Page | Problem Page | Code Editor |
|---|---|---|
| ![Home](docs/home.png) | ![Problem](docs/problem.png) | ![Editor](docs/editor.png) |

---

## 🌐 API Endpoints

### Auth Routes
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | New user register karo |
| `POST` | `/api/auth/login` | Login karo aur token lo |

### Problems Routes
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/problems` | Saari problems fetch karo |
| `GET` | `/api/problems/:id` | Ek problem ki detail |
| `POST` | `/api/problems/:id/submit` | Solution submit karo |

### User Routes
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/user/profile` | User profile dekho |
| `GET` | `/api/user/submissions` | Submission history |

---

## 🤝 Contributing

Contributions, issues, aur feature requests sab welcome hain! 🙌

**Steps to contribute:**

```bash
# 1. Repo fork karo
# 2. Feature branch banao
git checkout -b feature/amazing-feature

# 3. Changes commit karo
git commit -m "feat: add amazing feature"

# 4. Push karo
git push origin feature/amazing-feature

# 5. Pull Request open karo
```

**Commit message format:**
- `feat:` — naya feature
- `fix:` — bug fix
- `docs:` — documentation update
- `style:` — UI/styling changes

---

## 👨‍💻 Author

<div align="center">
  <h3>Divyansh Kau</h3>
  <p>
    <a href="https://github.com/Divyanshkau">
      <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />
    </a>
  </p>
</div>

---

## 📄 License

Yeh project **MIT License** ke under open-source hai. Details ke liye [LICENSE](LICENSE) file dekho.

---

<div align="center">

**Agar yeh project useful laga toh ⭐ star zaroor do — bohot motivation milta hai!**

*Happy Coding! 🚀*

</div>
