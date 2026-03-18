# SignalR.DeliveryTracker

A real-time food delivery tracking application built with **ASP.NET Core**, **SignalR**, and **.NET MAUI**.

Demonstrates production-grade SignalR patterns including authentication, groups, targeted messaging, background services, and scale-out — all within a Clean Architecture structure.

## Tech Stack

**Server** — ASP.NET Core 9, SignalR, Clean Architecture (CQRS/MediatR), Entity Framework Core, JWT Authentication, FluentValidation

**Client** — .NET MAUI (Android, iOS, Windows, macOS)

## Features

- **Real-time order tracking** — Customers see live driver location updates on a map
- **Role-based hubs** — Separate flows for customers, drivers, and restaurant staff
- **SignalR Groups** — Driver-specific and order-specific channels
- **JWT Authentication** — Secured hub connections with token-based auth
- **IHubContext + MediatR** — Server-initiated messages from domain events and background workers
- **Redis Backplane** — Horizontal scale-out across multiple server instances
- **Azure SignalR Service** — Cloud-hosted hub for production deployments

## Project Structure

```
src/
├── Server/
│   ├── DeliveryTracker.Api/              # Web API + SignalR hub endpoints
│   ├── DeliveryTracker.Application/      # CQRS handlers, validators, hub interfaces
│   ├── DeliveryTracker.Domain/           # Entities, enums, domain events
│   └── DeliveryTracker.Infrastructure/   # EF Core, Redis, Azure SignalR config
└── Client/
    └── DeliveryTracker.Maui/             # MAUI app with real-time UI

tests/
├── DeliveryTracker.Application.Tests/
└── DeliveryTracker.Maui.Tests/
```

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (or LocalDB)
- (Optional) [Redis](https://redis.io/) — for scale-out
- (Optional) [Azure SignalR Service](https://azure.microsoft.com/en-us/products/signalr-service) — for cloud deployment

### Run the Server

```bash
cd src/Server/DeliveryTracker.Api
dotnet run
```

### Run the MAUI Client

```bash
cd src/Client/DeliveryTracker.Maui
dotnet build -t:Run -f net9.0-android
```

## Architecture

The server follows **Clean Architecture** with CQRS via MediatR. SignalR hubs are thin — all business logic lives in Application layer handlers. Real-time notifications are dispatched through `IHubContext<T>` from MediatR notification handlers and background services.

```
API Layer          → Hubs, Controllers, Middleware
Application Layer  → Commands, Queries, Notification Handlers, Hub Interfaces
Domain Layer       → Entities, Events, Enums
Infrastructure     → EF Core, SignalR Config, Redis Backplane
```

## Key SignalR Patterns Demonstrated

| Pattern | Description |
|---------|-------------|
| Hub Authentication | JWT bearer token validation on hub connections |
| Groups | Dynamic group management for orders and drivers |
| Strongly-typed Hubs | `IDeliveryHub` interface for compile-time safety |
| IHubContext | Sending messages from outside the hub (background services, MediatR handlers) |
| Connection Management | Tracking online users, handling reconnection |
| Redis Backplane | Multi-instance message distribution |
| Azure SignalR Service | Offloading connection management to the cloud |

## License

MIT
