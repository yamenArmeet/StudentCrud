# StudentCrud

[![Build Status](https://img.shields.io/github/actions/workflow/status/yamenArmeet/StudentCrud/dotnet.yml?branch=main)](https://github.com/yamenArmeet/StudentCrud/actions)
[![.NET](https://img.shields.io/badge/.NET-6%2B-blue)](https://dotnet.microsoft.com)

A C#/.NET application that demonstrates CRUD operations for managing student records using ASP.NET Core Razor Pages and Entity Framework Core.

---

## 📌 Table of Contents

1. [Features](#features)
2. [Getting Started](#getting-started)

   * [Prerequisites](#prerequisites)
   * [Installation](#installation)
   * [Configuration](#configuration)
   * [Run the Project](#run-the-project)
3. [Testing](#testing)
4. [Usage](#usage)
5. [Project Structure](#project-structure)
6. [Technologies & Tools](#technologies--tools)
7. [Contributing](#contributing)
8. [Contact](#contact)

---

## 🚀 Features

* Add, edit, view, and delete student records
* ASP.NET Core Razor Pages UI
* Entity Framework Core for database access
* Easy to extend and maintain

---

## 🛠 Getting Started

### Prerequisites

* .NET SDK (6.0 or newer)
* IDE (Visual Studio / VS Code / Rider)
* Git
* SQL Server or localdb for database

### Installation

```bash
git clone https://github.com/yamenArmeet/StudentCrud.git
cd StudentCrud
dotnet restore
dotnet build
```

### Configuration

If the project uses a database, configure the connection string in `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=StudentCrudDb;Trusted_Connection=True;"
}
```

Otherwise, no additional configuration is required.

### Run the Project

Launch the project:

```bash
dotnet run --project StudentCrud
```

Or open the solution in Visual Studio and run the project directly (F5).

---

## ✅ Testing

Run all tests (if any) with:

```bash
dotnet test
```

Ensure all tests pass before merging changes.

---

## 📋 Usage

1. Launch the application.
2. Add new student records through the web interface.
3. View, edit, or delete existing student records.
4. Optionally, extend the application with additional features as needed.

---

## 💾 Project Structure

```
StudentCrud/
├── StudentCrud.csproj           # Main project file
├── Program.cs                   # Application entry point
├── Pages/                       # Razor pages / UI components
├── Models/                      # Student model
├── Data/                        # Database context / repository
├── appsettings.json             # Configuration file
└── README.md                    # Project documentation
```

---

## 🧰 Technologies & Tools

* **C# / .NET 6+**
* ASP.NET Core (Razor Pages)
* Entity Framework Core (for data access)
* SQL Server or in-memory database
* Dependency Injection

---

## 🤝 Contributing

We welcome contributions! To contribute:

1. Fork the repository
2. Create a feature branch:

```bash
git checkout -b feature/YourFeatureName
```

3. Implement your changes
4. Write tests if applicable
5. Run all tests locally
6. Commit with descriptive messages
7. Create a Pull Request (PR)

---

## 📬 Contact

**Yamen Armeet**  
GitHub: [yamenArmeet](https://github.com/yamenArmeet)  
Email: [yamen.nasri.armeet@gmail.com](mailto:yamen.nasri.armeet@gmail.com)

---

*Thank you for using or contributing to StudentCrud!*
