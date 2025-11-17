# 🛠️ Installation Guide

## Requirements

-   Windows 10/11
-   Visual Studio 2022
-   .NET SDK 8 or 9
-   SQL Server / LocalDB
-   Git

## Clone the Repository

``` bash
git clone https://github.com/<your-username>/AutoTuner.git
cd AutoTuner
```

## Database Setup

Edit `appsettings.json`:

``` json
"DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=AutoTunerDb;Trusted_Connection=True;"
```

## Apply Migrations

``` bash
dotnet ef database update
```

## Run the App

``` bash
dotnet run
```
