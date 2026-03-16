# FleetForward – C# Business Layer

This repository contains the **C# / .NET business layer** of the FleetForward system.  
It connects the **Blazor client interface** with the **Java data server** using **gRPC**.

---

## Architecture

```
Blazor UI
    │
    ▼
C# Business Layer (.NET)
    │
    │ gRPC
    ▼
Java Data Server
    │
    ▼
PostgreSQL
```

---

## Tech Stack

- C#
- .NET
- Blazor
- gRPC
- Protocol Buffers

---

## Features

- Business logic for fleet operations
- Communication with Java backend using gRPC
- Data processing between UI and server
- Structured service-based architecture

---

## Project Structure

```
FleetForward_CSharp
 ├── Models
 ├── Services
 ├── gRPC
 ├── ViewModels
 └── Program.cs
```

---

## Running the Project

Build and run the project:

```
dotnet run
```

The application will start and connect to the **FleetForward Java server** via gRPC.
