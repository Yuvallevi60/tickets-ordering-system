# Tickets Ordering System (Manage Your Tickets)

A Windows desktop app for managing ticket sales for live events: halls, events, show dates, orders, users and revenue reports.
Built in C# with WPF and MongoDB as my graduation project.

It is meant for production companies, venue owners, or ticketing companies that sit between ticket buyers and event organizers.

![Main window after login](docs/screenshots/main-window.png)

## Screenshots

**Booking seats from the hall's seat map**

![Add order with seat selection](docs/screenshots/add-order-seat-map.png)

**List view with filters, print and soft delete/restore**

![Occurrence list](docs/screenshots/occurrence-list.png)

**Revenue report by event, hall and date**

![Revenue report](docs/screenshots/revenue-report.jpg)

*All data in the screenshots is made up for demonstration.*

## Features

- **Users and permissions**: each user is an employee with their own ID, password and set of permissions. A built-in Admin user has every permission and cannot be edited or deleted.
- **User session states**: active, inactive and logged-out states with timers. Inactive users are logged out automatically.
- **Halls**: manage venues with different seating layouts (theatre, thrust, traverse) and their facilities.
- **Events and occurrences**: create events, schedule occurrences (show dates) in halls, and approve occurrences on behalf of the hall.
- **Orders**: book seats for an occurrence by picking them on a seat map of the hall.
- **Dynamic ticket pricing**: each event uses one pricing method: fixed, early bird, last minute, availability-based (price rises as seats fill up) or demand-based (discount grows while no new orders come in).
- **Lists, filters and reports**: every object type has a list view with filters (and undo filter), printable reports, and soft delete with restore.
- **Revenue reports**: produce revenue reports by chosen parameters and categories.
- **Automatic cleanup**: on startup, past occurrences and their orders are archived.

## Architecture

The solution is split into three tiers, one project each:

| Project | Role |
|---|---|
| `UITier` | WPF user interface, built with the MVVM pattern (Views, ViewModels, converters, hall seat maps). |
| `LogicalTier` | Business logic: domain objects (User, Hall, Event, Occurrence, Order), validation, pricing, user states and reports. |
| `DataBaseTier` | Data access: generic CRUD operations on MongoDB collections. |

Design patterns used:

- **MVVM**: separates the WPF views from their logic.
- **Strategy**: the ticket pricing methods (`LogicalTier/TicketPricing`).
- **State**: the user session states and their timers (`LogicalTier/UserState`).
- **Memento**: saves a list's state before a filter is applied, so it can be restored (`LogicalTier/Memento`).

## Tech stack

- C# / .NET 6 (`net6.0-windows`)
- WPF
- MongoDB (MongoDB.Driver)
- Extended.Wpf.Toolkit, Microsoft.Xaml.Behaviors.Wpf

## Getting started

### Requirements

- Windows
- .NET 6 SDK or newer (Visual Studio 2022 recommended)
- A MongoDB database: a free MongoDB Atlas cluster or a local MongoDB server

### 1. Set the connection string

The app reads the MongoDB connection string from the `MONGODB_CONNECTION_STRING` environment variable. It is not stored in the code.

PowerShell (saved for your Windows user; open a new terminal or restart Visual Studio afterwards):

```powershell
setx MONGODB_CONNECTION_STRING "mongodb+srv://<user>:<password>@<cluster-host>/"
```

For a local MongoDB server:

```powershell
setx MONGODB_CONNECTION_STRING "mongodb://localhost:27017"
```

If you use Atlas, also add your IP address under **Network Access**.

The app uses a database named `ManageYourTicketsDB` and creates its collections automatically.

### 2. Run

Open `ManageYourTickets.sln` in Visual Studio and run the `UITier` project, or from the command line:

```powershell
dotnet run --project UITier
```

### 3. Log in

On first start the app creates the default Admin user:

- **User ID:** `0`
- **Password:** `Admin`

This is the built-in demo login described in the user guide. Use it to create halls, events and regular users.

## Documentation

The `Documents (Hebrew)` folder holds the full project documents, in Hebrew:

- User guide
- Requirements and analysis document
- Design document
