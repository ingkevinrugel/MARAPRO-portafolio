<div align="center">

# MARAPRO

### Management system for shrimp processing plants

**Follows every batch from the moment its arrival is scheduled until it is frozen and packed.**

[The problem](#the-problem) · [Modules](#modules) · [Architecture](#architecture) · [Technologies](#technologies) · [My role](#my-role)

**English** · [Español](README.es.md)

</div>

> [!IMPORTANT]
> **Presentation page.** MARAPRO belongs to **Maramar S.A.** It is a project from my job, and I have permission to mention it. The code is private: this page contains no code, screenshots or system data.

## The problem

In a shrimp processing plant, every batch passes through many hands: the people who schedule the raw material, receive it, check its quality, weigh and grade it, and freeze and pack it. When each area keeps its own records, it is hard to know what stage a batch is in, what happened to it before, and whether the weights add up.

MARAPRO brings those records together in one system. Each stage builds on what the previous one recorded, so the history of a batch can be followed from start to finish.

## Modules

| Area | What it covers |
|---|---|
| **Supply** | Raw material scheduling, transport and purchase orders |
| **Receiving and quality** | Arrival of batches at the plant and quality control |
| **Processing** | Weighing, deheading and grading |
| **Freezing and packing** | Freezing, packing and labels |
| **Value-added products** | Product requests for the value-added lines |
| **Warehouse** | Inventory of supplies and finished goods with QR codes, and material requests |
| **Sales and export** | Sales orders and production orders |
| **Management** | Dashboard, approvals, reports and notifications |

## Architecture

![Diagram: administration and plant managers use the web app, and plant staff use the Android mobile app. Both connect to the API, which connects to the database, the company ERP and the digital scales.](docs/img/architecture.png)

- **The web app** is used for management, approvals and reports.
- **The mobile app** records the work where it happens on the plant floor.
- **The API** serves both apps, holds the business rules, and communicates with the ERP and the scales. It is organized in layers, following Clean Architecture.

## Technologies

| Part | Technologies |
|---|---|
| **Web app** | React · Vite · Tailwind CSS |
| **Mobile app** | React · Capacitor · Android |
| **API** | C# · ASP.NET Core |
| **Data** | SQL Server · Entity Framework Core |
| **Integrations** | SAP Business One · digital scales |
| **Documents and reports** | Excel · PDF |

## My role

I was the **main developer**: I did almost all of the development, working with my project leader, and took part in the whole life cycle of the system:

- **Requirements:** defining what the system had to do.
- **Development:** web app, mobile app, API, database, and integration with the ERP and the scales.
- **Deployment:** releasing the system to production.
- **Support:** assisting with the system once it was in use.

My project leader contributed the initial codebase and the warehouse inventory module.
