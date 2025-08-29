# 🛒 Online Shopping Watch System

This is a **web-based e-commerce system** developed using **PHP, HTML, CSS, JavaScript, and MySQL**.  
It was built as an academic project to simulate an online shopping platform with product management, ordering, and database integration.

---

## 🚀 Features
- 🏬 Product listing with categories  
- 🔍 Search and filter products  
- 🛒 Shopping cart functionality  
- 💳 Checkout process (basic)  
- 👤 User registration & login  
- 📊 Admin panel for product management  

---

## 🛠️ Tech Stack
- **Frontend**: HTML, CSS, JavaScript  
- **Backend**: PHP  
- **Database**: MySQL (phpMyAdmin via XAMPP)  
- **IDE**: Visual Studio  

---

## 📂 Project Structure
- qtime/ # Main PHP source code
- qtime.sql # Database schema
- LICENSE # MIT License
- README.md # Project documentation
- .gitattributes # Git settings]

---

## ⚙️ Installation & Setup (Visual Studio + XAMPP)

1. **Install Requirements**
   - [Visual Studio](https://visualstudio.microsoft.com/)  
   - [XAMPP](https://www.apachefriends.org/) (Apache + MySQL)  
   - PHP installed and added to PATH  

2. **Clone the Repository**
   ```bash
   git clone https://github.com/wilson681/Online-Shopping-System-Watch.git
3. **Open Project in Visual Studio**
- Open **Visual Studio**  
- Go to **File → Add → New Workplace Folder**  
- Select the project folder (`Online-Shopping-System-Watch`)  

4. **Import Database**
- Start **XAMPP** (make sure Apache and MySQL are running)  
- Open [phpMyAdmin](http://localhost/phpmyadmin)  
- Create a new database (e.g., `qtime`)  
- Import the `qtime.sql` file  

5. **Run the PHP Server**
- In Visual Studio, open a **Terminal**  
- Navigate to the project folder (`qtime/`)  
- Run:
  ```bash
  php -S localhost:80

---
Access the Project

Open your browser and go to:
```bash
http://localhost/qtime
