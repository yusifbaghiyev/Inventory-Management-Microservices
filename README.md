# Inventory management (microservices version)

This is an older version of my inventory app. I built it as microservices mainly to learn how that
architecture works in practice. The app we use now is the same system rewritten as a modular monolith
(private repository, screenshots on [baghi.dev](https://baghi.dev/en/#projects)).

The version before this one was a desktop program:
[inventory-system-desktop](https://github.com/yusifbaghiyev/inventory-system-desktop).

## What it does

It keeps track of IT equipment: which department and which person has each device, and every move a
device makes.

- products with photos, categories and departments;
- transfers between departments, with the full history of each device;
- an approval step: a user without direct rights sends a request, and a manager approves or rejects it;
- notifications in the app over SignalR and to a WhatsApp group;
- three roles: Admin, Manager and User;
- search that understands Azerbaijani letters;
- PDF and Word reports.

## How it is split

| Service | What it does |
|---|---|
| API Gateway | routes requests to the services (Ocelot) |
| Identity | sign-in, users and roles |
| Product | products, categories and departments |
| Route | transfers and the history of each device |
| Approval | approval requests |
| Notification | in-app notifications and WhatsApp messages |
| Web | the user interface |

The services talk to each other over RabbitMQ. Each one has the same four projects: API, Application,
Domain and Infrastructure, and its commands and queries go through MediatR. Everything runs on .NET 8
with PostgreSQL and EF Core. Logs go to Seq through Serilog.

## Running it

Each service starts on its own with the .NET 8 SDK:

```bash
cd ProductService.API
dotnet run
```

Ports in development: Web 5051, API Gateway 5000, Product 5001, Route 5002, Identity 5003, Approval 5004,
Notification 5005. The five services show Swagger at `/swagger`.

`docker-compose.yml` starts everything together: PostgreSQL, RabbitMQ, the services, Seq and nginx.
It reads its settings from a `.env` file next to it:

```env
DB_USER=
DB_PASSWORD=
RABBITMQ_USER=
RABBITMQ_PASSWORD=
JWT_SECRET_KEY=
JWT_ISSUER=
JWT_AUDIENCE=
SEQ_ADMIN_PASSWORD=
WHATSAPP_INSTANCE_ID=
WHATSAPP_API_TOKEN=
WHATSAPP_GROUP_ID=
```

The nginx container also expects an `nginx.conf` and certificates in `ssl/` beside the compose file.
A config to start from is in `InventoryManagement.Web/nginx/`.

The first run seeds a demo admin account (`admin` / `Admin12345`).
