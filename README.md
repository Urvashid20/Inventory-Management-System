# 🏪 Inventory Management System

**Inventory Management System** is a modern and responsive desktop application built using **C# and .NET (Windows Forms)**. It helps businesses efficiently manage Products, Categories, Customers, Users, and Orders, with a flat, modern interface, side menus, drop-downs, and full CRUD functionality.

---

## 🚀 Key Features

- 🖥️ Create flat and modern forms  
- 📑 Side menu with drop-down or sliding submenus  
- 🔄 Methods to show and hide submenus dynamically  
- 🎨 Customize submenu and buttons  
- 🧩 Open child forms in a panel  
- 📱 Responsive and adaptable user interface and user controls  
- 📦 Manage Products: Insert, Update, Delete  
- 🗂️ Manage Categories: Insert, Update, Delete  
- 👥 Manage Customers: Insert, Update, Delete  
- 👤 Manage Users: Insert, Update, Delete  
- 🛒 Manage Orders: Insert, Update, Delete  

---

## 🛠️ Technologies Used

- **Backend & Frontend:** C#, .NET (Windows Forms)  
- **Database:** SQL Server  
- **IDE:** Visual Studio  
- **UI Design:** Flat modern forms, side menus, and panels  

---

## 📂 Project Structure

- `InventoryManagementSystem.sln` – Visual Studio solution file  
- `Forms/` – All forms including Login, Main, User, Customer, Category, Product, and Order forms  
- `Database/` – SQL Server tables and scripts  
- `Program.cs` – Entry point of the application  
- `App.config` – Database connection configuration  

---

## 💻 How It Works

1. **Login System:** Users log in with credentials validated against the database.  
2. **Main Form Navigation:** Side menu with expandable submenus opens the corresponding child forms in the main panel.  
3. **CRUD Operations:** Each module (User, Customer, Category, Product, Order) allows adding, updating, deleting, and viewing records.  
4. **Dynamic UI:** Menus can be shown or hidden dynamically; child forms load inside the main panel.  
5. **Database Interaction:** Uses **ADO.NET** to connect to SQL Server for inserting, updating, deleting, and fetching data.  

---

## 💻 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Urvashid20/Inventory-Management-System.git
