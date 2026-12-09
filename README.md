# 🏥 Hospital Appointment System

A console-based Java application that manages the day-to-day operations of a hospital: patients, doctors, appointments, billing and reports.

## 📌 Features

- **Patient Management:** add, view, search, update and delete patients
- **Doctor Management:** add, view, search, update and delete doctors
- **Appointment Management:** book, view, search and cancel appointments
- **Billing:** generate bills, view all bills, search a bill
- **Reports:** patient, doctor, appointment and billing reports, plus a hospital summary
- Input validation (duplicate IDs, invalid age, invalid menu choices)

## 🛠️ Tech Stack

- Language: Java (JDK 8 or higher)
- Interface: Command line (Scanner-based menu)
- Concepts: OOP, packages, service layer, collections (`List`)

## 📁 Project Structure

```
Hospital-Appointment-System/
├── Main.java
├── model/        # Entity classes (Patient, Doctor, Appointment, Bill)
├── service/      # Business logic (PatientService, ...)
├── .gitignore
├── LICENSE
└── README.md
```

## ▶️ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/Pratik-09-droid/Hospital-Appointment-System.git
   cd Hospital-Appointment-System
   ```
2. Compile
   ```bash
   javac Main.java model/*.java service/*.java
   ```
3. Run
   ```bash
   java Main
   ```

## 📋 Main Menu

```
========================================
       HOSPITAL APPOINTMENT SYSTEM
========================================
1. Patient Management
2. Doctor Management
3. Appointment Management
4. Billing
5. Reports
6. Exit
```

## 🚀 Future Improvements

- Store data in a database (MySQL / SQLite) instead of memory
- Add a GUI using JavaFX or Swing
- Add login for admin, doctor and receptionist roles

## 👤 Author

**Pratik Singh**
GitHub: [@Pratik-09-droid](https://github.com/Pratik-09-droid)

## 📄 License

This project is licensed under the MIT License.
