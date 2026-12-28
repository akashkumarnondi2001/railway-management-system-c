# 🚆 Railway Management & Ticket Booking System (C)

A menu-driven console **Railway Management System** built in **C** utilizing line-by-line persistent file handling, role-based **Admin** and **User** portals, train schedule management, ticket purchasing, and passenger support modules.

---

### ✨ Key Features

* **Dual Role-Based Portals (`home`):**
  * **Admin Portal (`Admin_menu` / `Admin`):** Authenticated administrative dashboard with full control over schedules, train records, ticket logs, user accounts, complaints, helpline contacts, and public notices.
  * **User Portal (`User_menu`):** Passenger interface for checking upcoming train schedules, browsing train lists, purchasing tickets, viewing notices, and submitting complaints.
* **Persistent File CRUD Engine (`print_file`, `delete_file_row`, `replace_row`):**
  * Reads, appends, updates specific rows (`rep-file.tmp`), and deletes records (`temp-file.tmp`) across local data files without external database dependencies.
* **Core Railway Modules:**
  * **Upcoming Train Schedule & Train List:** Add, update, view, and delete train routes and departure timetables.
  * **Ticket Purchase:** Book train tickets and maintain purchase records.
  * **User Account Management:** View and manage registered passenger accounts.
  * **Notice Board, Helpline & Complaint Center:** Publish railway announcements, display emergency helpline contacts, and review passenger reports.

---

### 🛠️ Tech Stack & Compatibility

* **Language:** C (`<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<time.h>`, `<windows.h>`, `<conio.h>`)
* **Core Concepts:** Line-based File I/O (`fopen`, `fgets`, `fputs`, `fgetc`, `remove`, `rename`), Modular Functions, Role-Based Menu Navigation
* **Platform:** Designed for Windows console environments using **MinGW / GCC** (VS Code, Code::Blocks, Dev-C++)

---

### 🚀 How to Compile & Run (Windows)

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd railway-management-system-c
   ```
2. **Compile the code (using GCC/MinGW):**
   ```bash
   gcc railway_management_system.c -o railway_system.exe
   ```
3. **Run the executable:**
   ```bash
   railway_system.exe
   ```
