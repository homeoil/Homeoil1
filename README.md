# 🛢️ HomeOil  
**Book professional oil changes at your home — with instant email confirmation + PDF invoice.**

---

## 🚀 Features
- 🏠 At-home oil change booking form  
- ✅ Choose oil brand (Mobil 1, Castrol, Valvoline)  
- 📅 Pick appointment date & enter service details  
- 📧 Automatic confirmation email sent to customer  
- 📎 Branded PDF invoice attached to email  
- 🎨 Matching logo + colors in emails & PDF  

---

## 📂 Project Structure
```
homeoil/
├── public/            # Frontend website (HTML, CSS, logo, etc.)
│   ├── index.html     # Booking form
│   ├── thankyou.html  # Confirmation page
│   ├── error.html     # Error page
│   └── logo.png       # HomeOil logo
├── server.js          # Node.js backend (Express)
├── package.json       # Dependencies & start script
└── invoices/          # Saved PDF invoices (auto-generated)
```

---

## ⚙️ Setup (Local Development)

### 1. Clone Repo
```bash
git clone https://github.com/YOURUSERNAME/homeoil.git
cd homeoil
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Create a `.env` file in the project root:

```env
EMAIL_USER=youremail@gmail.com
EMAIL_PASS=your_app_password
PORT=10000
```

⚠️ If using Gmail, generate an **App Password** under Google Account → Security → App passwords.

### 4. Run Locally
```bash
npm start
```
Now open 👉 [http://localhost:5000](http://localhost:5000)  

---

## 🌍 Deployment (Render)

1. Push this repo to GitHub.  
2. Go to [Render](https://render.com) → **New + → Web Service**.  
3. Connect repo & configure:  
   - **Build Command**: `npm install`  
   - **Start Command**: `npm start`  
4. Add the same environment variables under **Settings → Environment**.  
5. Deploy and visit your live site 🎉  

---

## 📧 Example Booking Flow
1. Customer fills booking form  
2. Customer receives email confirmation with **logo + styled PDF invoice**  
3. Invoice also saved in `/invoices` folder  

---

## 👨‍💻 Author
Built with ❤️ for **HomeOil**.  
