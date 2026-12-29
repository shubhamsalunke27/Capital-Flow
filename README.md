# Capital Flow — Expense Tracker

![Capital Flow Project Screenshot](https://github.com/yash-phadtare/Capital-Flow/blob/main/img/screenshot.png?raw=true)

**Capital Flow** is a privacy-first expense management system built with **vanilla HTML, CSS, and JavaScript**. It runs entirely in the browser with no server or external database. All user data is stored locally in the browser using `localStorage`.

## ✨ Features

### 🔐 Secure Authentication

- **Password hashing** using PBKDF2 with SHA-256, salted with 150,000 iterations via the Web Crypto API.
- Passwords are never stored in plain text.
- **Login rate limiting** with temporary account lockout after repeated failed attempts.
- **24-hour session expiry** with automatic sign-out.
- **Legacy account migration** — existing plaintext passwords are transparently upgraded to secure hashes on the next successful login.
- Password visibility toggle for sign-in and account creation.

### 📊 Dashboard & Analytics

- Total spending
- Current month's spending
- Total expense count
- Average expense amount
- Category-wise spending breakdown
- Donut chart with ranked category legend
- Monthly spending bar chart covering the last 6 months
- Monthly budget tracking
- Over-budget warning
- Recent expenses preview

### 💰 Expense Management

- Add new expenses
- Edit existing expenses
- Delete expenses
- Unique tamper-resistant expense record IDs
- Search expenses
- Filter by category
- Sort table columns
- Inline form validation
- Clear and user-friendly error messages

### 📥 Data Export

- Export expenses as CSV
- Export respects the currently active search and category filters
- Formula-injection neutralization for improved spreadsheet safety

### 🎨 UI/UX

- Responsive design
- Mobile navigation menu
- Toast notifications
- Confirmation dialogs
- Accessible HTML markup
- Password visibility controls
- Clean and modern interface

## 🛠️ Technologies

- **HTML5** — Application structure
- **CSS3** — Responsive UI and styling
- **JavaScript (ES6+)** — Application logic
- **Web Crypto API** — PBKDF2 password hashing
- **localStorage** — Client-side data persistence
- **Font Awesome 6** — Icons
- **Google Fonts — Inter** — Typography

No frameworks, build tools, or backend dependencies are required.

## 🚀 Getting Started

### Prerequisites

You only need a modern web browser such as:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

No server or package installation is required.

### 1. Clone the Repository

```bash
git clone https://github.com/yash-phadtare/Capital-Flow.git
cd Capital-Flow
```

### 2. Run the Application

You can open `index.html` directly in your browser.

Alternatively, use a simple local static server:

```bash
python -m http.server
```

Then open:

```text
http://localhost:8000
```

> **Tip:** Using a local server provides a smoother development experience and more closely resembles a real web deployment.

## 📁 Project Structure

```text
Capital-Flow/
│
├── index.html                 # Dashboard
├── login.html                 # Sign-in page
├── signup.html                # Account creation
├── add-expense.html           # Add expense form
├── view-expense.html          # Expense management table
│
├── scripts/
│   ├── common.js              # Shared storage, authentication,
│   │                           # cryptography, notifications & helpers
│   ├── login.js               # Login, password verification,
│   │                           # rate limiting & legacy migration
│   ├── signup.js              # Registration & password hashing
│   ├── add-expense.js         # Add expense & validation
│   ├── view-expense.js        # CRUD, search, filter, sorting & CSV export
│   └── dashboard.js           # Analytics, charts & budget tracking
│
├── styles/
│   └── modern.css             # Application-wide stylesheet
│
├── img/
│   └── screenshot.png         # Project screenshot
│
└── LICENSE
```

## 📖 Usage

### 1. Create an Account

Open `signup.html` and create an account using:

- Username
- Email
- Strong password

### 2. Sign In

Open `login.html` and sign in to access your dashboard.

### 3. Add Expenses

Use the **Add Expense** page or the dashboard shortcut to record a new expense.

### 4. Manage Expenses

Open **View Expenses** to:

- Search expenses
- Filter by category
- Sort by different columns
- Edit expenses
- Delete expenses

### 5. Track Your Budget

Use the dashboard to monitor your monthly spending against your configured budget.

### 6. Export Your Data

Export your expenses as a CSV file whenever required. The export automatically respects the active search and filter settings.

## 🔒 Security Notes

> **Important:** Capital Flow is a client-side application and should be considered a demonstration project rather than a production-grade financial application.

- Passwords are hashed using PBKDF2 through the Web Crypto API.
- Authentication and expense data are handled entirely in the browser.
- Data is scoped to the browser profile using `localStorage`.
- Clearing browser data can permanently remove stored application data.
- `localStorage` is **not encrypted storage** and should not be treated as a secure vault.
- A production implementation should use a secure backend for authentication, authorization, database persistence, session management, and server-side validation.
- Client-side security mechanisms alone cannot protect an application against a fully compromised browser environment.

## 🌱 Future Improvements

Potential future enhancements include:

- Backend API integration
- MySQL/PostgreSQL database
- Secure server-side authentication
- Multi-device synchronization
- Advanced financial analytics
- Recurring expenses
- Income tracking
- Multiple budgets
- PDF reports
- Cloud backup
- Two-factor authentication
- Dark mode
- Progressive Web App (PWA) support

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Commit your changes:

```bash
git commit -m "Add your feature"
```

4. Push the branch:

```bash
git push origin feature/your-feature
```

5. Open a Pull Request.

## 📄 License

This project is licensed under the **MIT License**.

See the [`LICENSE`](LICENSE) file for details.

---

## 👨‍💻 Author

**Shubham Salunke**

GitHub: [@shubham-salunke](https://github.com/shubhamsalunke27)

---

⭐ If you find **Capital Flow** useful, consider giving the repository a star!
