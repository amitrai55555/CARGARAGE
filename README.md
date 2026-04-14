
# 🚗 Car Garage Billing System

A Java-based console application for managing customer billing at an automobile garage. This system streamlines the process of adding customers, managing services, and generating invoices.



## ✨ Features

- **Customer Management**: Add and manage customer information with their vehicle details
- **Service Catalog**: Pre-configured list of automotive services with pricing
- **Invoice Generation**: Create detailed invoices for services provided
- **Interactive Menu**: User-friendly console interface for easy navigation
- **Data Persistence**: Store customer and service information during runtime

## 📁 Project Structure

```
CarGarageBilling/
├── src/
│   ├── Car.java                  # Car model class
│   ├── Customer.java             # Customer information class
│   ├── Service.java              # Service model class
│   ├── Invoice.java              # Invoice generation class
│   ├── GarageService.java        # Business logic and service management
│   └── GarageBillingApp.java     # Main application entry point
├── CarGarageBilling.iml          # IntelliJ IDEA project file
└── README.md                     # Project documentation
```

## 🏗️ Classes Overview

### 1. **GarageBillingApp.java** (Main Entry Point)
Handles the main menu and user interaction flow with three core options:
- Add a new customer
- Display and manage services for existing customers
- Exit the application

### 2. **Car.java** (Data Model)
Represents a vehicle with:
- `carNumber`: Unique identifier for the car
- `model`: Vehicle model name
- Getters for accessing car details

### 3. **Customer.java** (Data Model)
Stores customer information:
- `name`: Customer name
- `phone`: Contact phone number
- `car`: Associated Car object
- Getters to retrieve customer details

### 4. **Service.java** (Data Model)
Represents a service offering:
- `name`: Service name (e.g., "Car Wash", "Oil Change")
- `price`: Service cost in rupees
- Getters for service details

### 5. **Invoice.java** (Invoice Generation)
Creates and displays billing invoices:
- Maintains a list of services provided
- Calculates total amount automatically
- Formats and prints professional invoices with customer and car details

### 6. **GarageService.java** (Business Logic)
Core service management class that handles:
- Customer registration and storage (HashMap)
- Predefined service catalog loading
- Invoice creation workflow
- Service selection and billing

## 💼 Services Offered

The garage offers the following services:

| Service | Price (₹) |
|---------|-----------|
| Car Wash | 500 |
| Oil Change | 700 |
| Wheel Alignment | 300 |
| Tyre Replacement | 3000 |
| Puncture | 50 |

## 📦 Installation & Setup

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- IntelliJ IDEA or any Java IDE (or command line)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/amitrai55555/CarGarageBilling.git
   cd CarGarageBilling
   ```

2. **Open in IntelliJ IDEA**
   - Open IntelliJ IDEA
   - Click "File" → "Open"
   - Select the CarGarageBilling folder
   - Project will be recognized by the `.iml` file

3. **Compile the project** (If using command line)
   ```bash
   javac src/*.java
   ```

## ▶️ How to Run

### Using IDE
1. Open `GarageBillingApp.java` in your IDE
2. Click the "Run" button or press `Shift + F10` (IntelliJ)

### Using Command Line
```bash
cd CarGarageBilling
javac src/*.java
java -cp src GarageBillingApp
```

## 📝 Usage Example

```
------------------Amit Car Service Center------------------
1. Add Customer
2. Display Services
3. Exit
Enter your Choice:
1
Enter Customer Name:
John Doe
Enter Phone number:
9876543210
Enter Car Number:
DL01AB1234
Enter car Model:
Honda Civic
Customer added successfully!

1. Add Customer
2. Display Services
3. Exit
Enter your Choice:
2
Enter car number:
DL01AB1234
Available Services:
1. Car Wash - ₹500
2. Oil Change - ₹700
3. Wheel Alignment - ₹300
4. Tyre Replacement - ₹3000
5. Puncture - ₹50

Enter Service number to add or 0 to finish:
1
Service Done.
Enter Service number to add or 0 to finish:
2
Service Done.
Enter Service number to add or 0 to finish:
0

---------------Invoice---------------

Customer: John Doe | Phone: 9876543210 | Car: Honda Civic | Number: DL01AB1234
Services:
1 Car Wash: ₹500
2 Oil Change: ₹700
Total Amount: ₹1200

-------------Thank You---------------
```

## 🚀 Future Enhancements

- [ ] **Database Integration**: Connect to a database (MySQL, PostgreSQL) for persistent storage
- [ ] **GUI Implementation**: Develop a Swing/JavaFX graphical user interface
- [ ] **Service Management**: Add/edit/delete services dynamically
- [ ] **Search & Filter**: Find customers by name, phone, or car number
- [ ] **Report Generation**: Generate monthly/yearly billing reports
- [ ] **Payment Tracking**: Track payment status and due amounts
- [ ] **Tax Calculation**: Implement GST and other tax calculations
- [ ] **Email Invoices**: Send invoices via email to customers
- [ ] **User Authentication**: Admin login system for security
- [ ] **Service History**: Maintain historical records of services per customer

## 📧 Contact & Support

For any issues or questions about this project, please reach out to the repository owner.

## 📄 License

This project is provided as-is for educational and commercial use.

---

**Built with ❤️ by Amit**
