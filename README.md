# 🏠 EygarWeb – Modern Rental Platform (Like Airbnb)

**EygarWeb** is a modern web application built with **Next.js**, designed to simplify property rentals and bookings.  
It allows users to explore, list, and manage rental properties with a seamless and responsive experience.

---

## 🚀 Features

- 🏡 List and browse rental properties
- 📅 View property availability and booking options
- 👤 User authentication and profile management
- 💬 Real-time interactions and messaging
- ⚡ Optimized with Next.js for fast rendering
- ☁️ Ready for cloud deployment with PM2 & Nginx

---

## 🧰 Tech Stack

- **Frontend:** Next.js (React + TypeScript)
- **Styling:** Tailwind CSS / Shadcn UI
- **Backend:** Next.js API Routes
- **Database:** (Optional) PostgreSQL / MongoDB
- **Deployment:** PM2, Node.js, Nginx (for production)
- **Package Manager:** npm

---

## 🧑‍💻 Getting Started (Local Setup)

Follow these steps to run EygarWeb locally on your machine.

### 1️⃣ Clone the Repository

```bash
git clone git@github.com:charlicoder/eygarweb.git
cd eygarweb
````

### 2️⃣ Install Dependencies

Make sure you have **Node.js ≥ 18** and **npm ≥ 9** installed.

```bash
npm install
```

### 3️⃣ Run in Development Mode

```bash
npm run dev
```

Then open your browser and go to:

👉 **[http://localhost:3000](http://localhost:3000)**

This starts the development server with hot reload.

---

## 🏗️ Build for Production

When you’re ready to deploy:

```bash
npm run build
```

This creates an optimized production build in the `.next` directory.

To test locally in production mode:

```bash
npm run start
```

---

## ⚙️ Environment Variables

Create a `.env.local` file in the root directory and set up your environment variables:

```
NEXT_PUBLIC_API_URL=https://api.eygarweb.com
DATABASE_URL=your_database_url
NEXTAUTH_SECRET=your_auth_secret
```

*(Add more depending on your app configuration)*

---

## 🌐 Deploying in Production with PM2

You can deploy and manage your EygarWeb app using **PM2**, a production-grade process manager for Node.js.

### 1️⃣ Install PM2 (if not already installed)

```bash
npm install -g pm2
```

### 2️⃣ Build the Project

```bash
npm run build
```

### 3️⃣ Start the App with PM2

Use a custom port (e.g., 3001) to avoid conflicts:

```bash
pm2 start npm --name "eygarweb" -- run start -- -p 3001
```

### 4️⃣ Verify the App is Running

```bash
pm2 list
pm2 logs eygarweb
```

You should see:

```
App [eygarweb] online  | port:3001 | status: online
```

### 5️⃣ Save PM2 Process for Auto-Start on Boot

```bash
pm2 save
pm2 startup
```

---

## 🌍 Configure Nginx (Optional but Recommended)

To serve the app via your domain (e.g., `eygarweb.com`), configure **Nginx** as a reverse proxy.

Example `/etc/nginx/sites-available/eygarweb.conf`:

```nginx
server {
    server_name eygarweb.com www.eygarweb.com;

    location / {
        proxy_pass http://127.0.0.1:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Then enable it:

```bash
sudo ln -s /etc/nginx/sites-available/eygarweb.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## 🧹 PM2 Useful Commands

| Command                | Description                                    |
| ---------------------- | ---------------------------------------------- |
| `pm2 list`             | Show all running processes                     |
| `pm2 logs eygarweb`    | View live logs                                 |
| `pm2 restart eygarweb` | Restart the app                                |
| `pm2 stop eygarweb`    | Stop the app                                   |
| `pm2 delete eygarweb`  | Remove the app                                 |
| `pm2 save`             | Save current processes for startup             |
| `pm2 startup`          | Generate startup script for reboot persistence |

---

## 🧾 License

This project is licensed under the **MIT License**.
Feel free to modify and use for your own projects.

---

## 💬 Author

**Khondoker Md Mamunur Rashid**
[🌐 charlicoder.com](https://charlicoder.com)
[💼 LinkedIn](https://www.linkedin.com/in/charlicoder)
