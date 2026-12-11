<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F3A,50:1D9E75,100:EF9F27&height=200&section=header&text=EduCore&fontSize=70&fontColor=ffffff&fontAlignY=38&desc=Student%20Management%20System&descAlignY=60&descSize=20" alt="EduCore banner" width="100%"/>

### 🎓 Manage students, courses, attendance, grades & fees — all in one beautiful dashboard.

<br/>

![HTML5](https://img.shields.io/badge/HTML5-0B1F3A?style=for-the-badge&logo=html5&logoColor=EF9F27)
![CSS3](https://img.shields.io/badge/CSS3-1D9E75?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-EF9F27?style=for-the-badge&logo=javascript&logoColor=0B1F3A)
![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-0F6E56?style=for-the-badge)
![Single File](https://img.shields.io/badge/Single-File%20App-BA7517?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-132742?style=for-the-badge)

<br/>

[✨ Features](#-features) •
[🚀 Quick Start](#-quick-start) •
[🧭 Modules](#-modules) •
[🗂 Structure](#-project-structure) •
[🔌 Backend](#-connecting-a-backend-optional) •
[🔐 Security](#-security-notice)

</div>

---

## 📖 About

**EduCore** is a lightweight, browser-based **Student Management System** built for schools, colleges and training institutes. The entire app lives in **one HTML file** — no installation, no build tools, no server. Just open it and start managing your institution.

> 💡 **Try it instantly** — open the file, then sign in with the demo account below.

<div align="center">

| 🔑 Demo Credentials | |
|:---:|:---:|
| **Email** | `admin@educore.com` |
| **Password** | `admin123` |

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 👩‍🎓 Student Management
Add, view, edit and delete students with course, year, contact info, date of birth, address and CGPA. Filter by **Active**, **Inactive** or **Fee Pending**.

### 📚 Course Catalogue
Organise courses by code, department, duration, assigned faculty and fee. Comes pre-seeded with 5 sample courses.

### 🗓 Attendance Tracking
Pick a course, mark attendance for each student and save in one click.

</td>
<td width="50%" valign="top">

### 📝 Grades
Enter marks per course with **automatic total calculation**.

### 💰 Fee Management
Create, edit and delete fee records, and flip them between **⏳ Pending** and **✅ Paid**.

### 👨‍🏫 Faculty Directory
Manage faculty members with built-in search and filters.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📊 Reports &nbsp;•&nbsp; 🔍 Global Search &nbsp;•&nbsp; 🔐 Role-based Accounts &nbsp;•&nbsp; 🖨 Print-ready
Generate **Enrollment**, **Attendance**, **Grade** and **Fee Collection** reports and print them straight from the browser. Sign up as **Admin**, **Faculty** or **Student**.

</td>
</tr>
</table>

---

## 🚀 Quick Start

```text
1️⃣  Download the HTML file
2️⃣  Double-click to open it in any modern browser
3️⃣  Log in with the demo account  (or register your own)
```

That's it. 🎉

| Requirement | Details |
|---|---|
| 🌐 Browser | Chrome, Edge, Firefox or Safari (latest) |
| 📦 Installation | None |
| 🖥 Server | Not required |
| 📶 Internet | Only for Google Fonts (falls back to system fonts offline) |

---

## 🧭 Modules

```mermaid
flowchart LR
    A([🔐 Login]) --> B[📊 Dashboard]
    B --> C[👩‍🎓 Students]
    B --> D[📚 Courses]
    B --> E[🗓 Attendance]
    B --> F[📝 Grades]
    B --> G[💰 Fees]
    B --> H[👨‍🏫 Faculty]
    B --> I[📈 Reports]
    B --> J[⚙️ Settings]

    style A fill:#0B1F3A,color:#fff,stroke:#0B1F3A
    style B fill:#1D9E75,color:#fff,stroke:#0F6E56
    style I fill:#EF9F27,color:#0B1F3A,stroke:#BA7517
```

| Module | What you can do |
|:---|:---|
| 📊 **Dashboard** | Quick stats and summaries at a glance |
| 👩‍🎓 **Students** | Full CRUD, search, status filter, detail view |
| 📚 **Courses** | Add courses with department, duration, faculty & fee |
| 🗓 **Attendance** | Per-course attendance marking |
| 📝 **Grades** | Mark entry with auto-totals |
| 💰 **Fees** | Track, edit and mark payments |
| 👨‍🏫 **Faculty** | Directory with search & filters |
| 📈 **Reports** | Four printable report types |
| ⚙️ **Settings** | Institution details & API configuration |

---

## 🎨 Design

<div align="center">

![Navy](https://img.shields.io/badge/Navy-%230B1F3A-0B1F3A?style=flat-square)
![Teal](https://img.shields.io/badge/Teal-%231D9E75-1D9E75?style=flat-square)
![Gold](https://img.shields.io/badge/Gold-%23EF9F27-EF9F27?style=flat-square)
![Cream](https://img.shields.io/badge/Cream-%23FAF8F3-FAF8F3?style=flat-square&labelColor=gray)

**Typography:** *Playfair Display* for headings · *DM Sans* for body text

</div>

- Collapsible sidebar navigation
- Modal forms and toast notifications
- Clean card-based layout with soft shadows

---

## 🛠 Tech Stack

| Layer | Technology |
|:---|:---|
| 🧱 Markup | HTML5 |
| 🎨 Styling | CSS3 — custom properties, flexbox, grid |
| ⚡ Logic | Vanilla JavaScript (zero frameworks) |
| 💾 Storage | Browser `localStorage` |
| 🔤 Fonts | Google Fonts |
| 🔌 Optional API | REST via `fetch` with Bearer-token auth |

---

## 🗂 Project Structure

```text
📦 EduCore
 └── 📄 EduCore.html
      ├── 🎨 <style>    Theme variables, layout, components, modals
      ├── 🧱 <body>     Login screen + 9 page sections + modals
      └── ⚡ <script>   Auth · Navigation · CRUD · Reports · Helpers
```

<details>
<summary><b>📄 Page sections inside the file</b></summary>

<br/>

`page-dashboard` · `page-students` · `page-courses` · `page-attendance` · `page-grades` · `page-fees` · `page-faculty` · `page-reports` · `page-settings`

</details>

<details>
<summary><b>💾 localStorage keys</b></summary>

<br/>

| Key | Holds |
|:---|:---|
| `ec_students` | Student records |
| `ec_courses` | Course catalogue |
| `ec_attendance` | Attendance data |
| `ec_grades` | Marks and totals |
| `ec_fees` | Fee records |
| `ec_faculty` | Faculty members |
| `ec_accounts` | Registered accounts |
| `ec_user` / `ec_token` | Current session |

To reset the app, clear the site data in your browser.

</details>

---

## 🔌 Connecting a Backend (Optional)

EduCore works fully offline, but can talk to a REST API.

1. Open **Settings → API Configuration**
2. Enter your API URL (default: `http://localhost:5000/api`)
3. Click **Test Connection** — it calls `/health` on your server
4. Click **Save URL**

Requests are sent as JSON with an `Authorization: Bearer <token>` header. If the backend is unreachable, the app keeps working locally.

---

## 🔐 Security Notice

> [!WARNING]
> EduCore is a **front-end demo**. Passwords are only Base64-encoded in `localStorage` — **not hashed or encrypted** — and authentication happens entirely in the browser.
> **Do not use it with real student data in production.**

For production, add a real backend with hashed passwords, server-side sessions/tokens and a proper database.

---

## 🗺 Roadmap

- [x] Students, courses, attendance, grades, fees, faculty
- [x] Printable reports
- [x] Optional API configuration
- [ ] Real backend & database (Node/Express, Django, …)
- [ ] Password hashing & enforced role permissions
- [ ] CSV / PDF export and data import
- [ ] Charts on dashboard and reports
- [ ] Email / SMS reminders for fees and attendance

---

## 🤝 Contributing

Contributions, ideas and bug reports are welcome!

1. 🍴 Fork the project
2. 🌿 Create a branch: `git checkout -b feature/amazing-idea`
3. 💾 Commit your changes: `git commit -m "Add amazing idea"`
4. 🚀 Push and open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. Add a `LICENSE` file to your repository before publishing.

---

<div align="center">

**Made with ❤️ for educators and students**

⭐ *If you find EduCore useful, give it a star!* ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EF9F27,50:1D9E75,100:0B1F3A&height=100&section=footer" alt="footer" width="100%"/>

</div>
