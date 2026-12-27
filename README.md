<div align="center">

# MARAPRO

### Management system for shrimp processing plants

**Follows every batch from the moment its arrival is scheduled until it is frozen and packed.**

[The problem](#the-problem) · [My role](#my-role) · [Challenges and solutions](#challenges-and-solutions) · [Modules](#modules) · [Architecture](#architecture) · [Technologies](#technologies)

**English** · [Español](README.es.md)

</div>

> [!IMPORTANT]
> **Presentation page.** MARAPRO belongs to **Maramar S.A.** It is a project from my job, and I have permission to mention it. The code is private: this page contains no code, screenshots or system data.

## The problem

In a shrimp processing plant, every batch passes through many hands: the people who schedule the raw material, receive it, check its quality, weigh and grade it, and freeze and pack it. When each area keeps its own records, it is hard to know what stage a batch is in, what happened to it before, and whether the weights add up.

MARAPRO brings those records together in one system. Each stage builds on what the previous one recorded, so the history of a batch can be followed from start to finish.

## My role

I was the **main developer**: I did almost all of the development, working with my project leader, and took part in the whole life cycle of the system, from requirements to support.

- **Built from start to finish:** weighing, deheading, grading, freezing and packing; purchase, sales and production orders; material requests, approvals, reports, and the connection to the digital scales.
- **Extended from the initial base:** scheduling, transport, receiving and quality control.
- **Beyond the code:** defining requirements, releasing to production and supporting the system in use.

My project leader contributed the initial codebase and the warehouse inventory module.

## Challenges and solutions

| Challenge | How it was solved |
|---|---|
| **Reliable weights** | The apps read the weight live from the digital scales, and calculate the weight per class and the yields. |
| **Stages in the right order** | A batch only moves forward when the previous stage meets its conditions, such as an accepted quality check. |
| **Approvals with a history** | A rejected record can be sent for approval again, and the reason for the rejection is kept. |
| **No half-saved records** | Operations that touch several records at once, such as receiving a batch, are saved completely or not at all. |
| **No double entry in the ERP** | Purchase, sales and production orders are created in the ERP from MARAPRO, without typing them again. |
| **Sales in two languages** | Sales orders can be reviewed and exported to PDF in Spanish or English. |

## Modules

| Area | What it covers |
|---|---|
| **Supply** | Raw material scheduling, transport and purchase orders |
| **Receiving and quality** | Arrival of batches at the plant and quality control |
| **Processing** | Weighing, deheading and grading |
| **Freezing and packing** | Freezing with temperature records, packing with code scanning, and labels |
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
| **Documents and reports** | Excel · PDF · custom-built charts |
