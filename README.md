# User Profile Card Generator

## 📌 Project Overview

User Profile Card Generator is a simple web application where users can enter their personal details such as name, bio, and image URL to generate a formatted profile card dynamically.

This project demonstrates frontend-backend communication using Python Flask and handling POST requests between UI and backend.

---

## 🚀 Features

- Generate dynamic user profile cards
- Accept user details through a form
- Display profile image using image URL
- Handle POST requests using Flask
- Simple and responsive user interface

---

## 🛠 Technologies Used

- HTML
- CSS
- Python Flask

---

## 📂 Project Structure

```plaintext
profile-card-generator/
│
├── app.py
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
├── README.md
└── .gitignore
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/profile-card-generator.git
```

### 2️⃣ Navigate to Project Folder

```bash
cd profile-card-generator
```

### 3️⃣ Install Flask

```bash
pip install flask
```

### 4️⃣ Run Application

```bash
python app.py
```

---

## ▶️ Run in Browser

Open:

```plaintext
http://127.0.0.1:5000/
```

---

## 🔄 Working Flow

1. User enters:
   - Name
   - Bio
   - Image URL

2. Frontend sends POST request to Flask backend

3. Backend processes form data

4. Profile card is generated dynamically

5. Generated card is displayed on the same page

---

## 📸 Sample Input

```plaintext
Name: Samretha
Bio: Full Stack Development Enthusiast
Image URL: https://example.com/profile.jpg
```

---

## 📸 Sample Output

```plaintext
---------------------------------
|         Profile Card          |
---------------------------------
|           [ Image ]           |
|                               |
|         Samretha              |
| Full Stack Development Enth.. |
---------------------------------
```

---

## 🎯 Learning Outcomes

- Understanding Flask POST requests
- Form handling in Flask
- Frontend-backend integration
- Dynamic content rendering
- Basic UI design

---

## 🔮 Future Enhancements

- Upload image from local device
- Edit profile functionality
- Download profile card
- Database integration
- Dark mode UI

---

## 👩‍💻 Author

Developed as an Internship Task Project using Python Flask.
