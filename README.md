# Expense Tracker App - ASP.NET Core MVC

A comprehensive expense tracking application built with ASP.NET Core MVC, featuring modern UI components and enterprise-level functionality.

## 🚀 Features

- **Category Management**: Full CRUD operations for expense categories
- **Transaction Management**: Complete transaction tracking with CRUD operations
- **Advanced Grid**: Data grid with paging and sorting capabilities
- **Interactive Dashboard**: Visual charts and analytics for expense insights
- **Responsive Design**: Modern UI with dockable sidebar navigation
- **Entity Framework Core**: Database operations with SQL Server integration

## 🛠️ Technology Stack

- **Framework**: ASP.NET Core 6.0 MVC
- **Database**: SQL Server with Entity Framework Core
- **UI Components**: Syncfusion EJ2 Components
- **Frontend**: Bootstrap, jQuery
- **API Documentation**: Swagger/OpenAPI

##  Prerequisites

- .NET 6.0 SDK
- SQL Server (LocalDB or full instance)
- Visual Studio 2022 or VS Code

##  Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Expense-Tracker-App-in-Asp.Net-Core-MVC.git
   cd Expense-Tracker-App-in-Asp.Net-Core-MVC
   ```

2. **Update connection string**
   - Open `appsettings.json` in the `Expense Tracker` folder
   - Update the connection string to point to your SQL Server instance

3. **Restore packages and run migrations**
   ```bash
   cd "Expense Tracker"
   dotnet restore
   dotnet ef database update
   ```

4. **Run the application**
   ```bash
   dotnet run
   ```

5. **Access the application**
   - Navigate to `https://localhost:5001` or `http://localhost:5000`

## 📁 Project Structure

```
Expense Tracker/
├── Controllers/          # MVC Controllers
│   ├── CategoryController.cs
│   ├── DashboardController.cs
│   ├── HomeController.cs
│   └── TransactionController.cs
├── Models/              # Data Models
│   ├── ApplicationDbContext.cs
│   ├── Category.cs
│   ├── Transaction.cs
│   └── ErrorViewModel.cs
├── Migrations/          # Entity Framework Migrations
├── wwwroot/            # Static files (CSS, JS, images)
└── Views/              # Razor Views (currently missing - needs restoration)
```

##  Configuration

### Database Connection
Update the connection string in `appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ExpenseTrackerDb;Trusted_Connection=true;MultipleActiveResultSets=true"
  }
}
```

### Syncfusion License
If you're using Syncfusion components in production, you'll need to add your license key in `Program.cs`.

## 📊 Key Features Explained

### Category Management
- Create, read, update, and delete expense categories
- Validation and error handling
- Responsive grid display

### Transaction Management
- Track income and expenses
- Category-based organization
- Date-based filtering and sorting

### Dashboard Analytics
- Visual representation of expense data
- Charts and graphs for better insights
- Summary statistics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Known Issues

- View files are currently missing and need to be restored from git history
- Syncfusion license key needs to be configured for production use

## 📞 Support

If you encounter any issues or have questions, please:
1. Check the [Issues](https://github.com/yourusername/Expense-Tracker-App-in-Asp.Net-Core-MVC/issues) page
2. Create a new issue with detailed information
3. Include steps to reproduce any bugs

##  Acknowledgments

- Built following ASP.NET Core MVC best practices
- UI components powered by Syncfusion EJ2
- Inspired by modern expense tracking applications

---

**Note**: This project is for educational and demonstration purposes. Make sure to configure your database connection and Syncfusion license before deploying to production.
