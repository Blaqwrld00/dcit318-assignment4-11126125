# 🏥 Medical Appointment Booking System  

A **C# Windows Forms application** that allows patients to book, view, and manage medical appointments with full **ADO.NET and SQL Server** support.  


## ✨ Features  
- 📅 **Book Appointments** – Schedule visits with available doctors  
- 👨‍⚕️ **View Doctors** – List doctors with specialties and availability  
- 🔍 **Search & Filter** – Find appointments by doctor, patient, or notes  
- 🛠 **Manage Appointments** – Update appointment details or delete bookings  
- 🗄 **Database Integration** – Secure SQL Server operations using ADO.NET  


## 🗄 Database Setup  
1. Run **`DatabaseSetup.sql`** in SQL Server Management Studio to:  
   - Create the database  
   - Add required tables  
   - Insert sample data  
2. Update the **connection string** in `App.config` to match your SQL Server settings.  


## 📂 Database Schema  

### Tables  
- **Doctors** → `DoctorID`, `FullName`, `Specialty`, `Availability`  
- **Patients** → `PatientID`, `FullName`, `Email`  
- **Appointments** → `AppointmentID`, `DoctorID`, `PatientID`, `AppointmentDate`, `Notes`  


## ⚙️ ADO.NET Integration  

### Components Used  
- **SqlConnection** → Handles DB connectivity  
- **SqlCommand** → Executes parameterized SQL queries  
- **SqlDataReader** → Reads and binds results to controls  
- **SqlDataAdapter** → Fills and manages `DataSet` objects  
- **DataSet** → Provides in-memory data storage  
