# AutoGarage

**Billing and inventory management for an automotive accessories shop in Oman**

AutoGarage runs on a single Windows PC. The shop can record purchases, find parts by barcode, issue invoices and track payments even when the internet is unavailable. A desktop shortcut starts the local ASP.NET Core server and opens the React application in a browser. SQL Server stores the shop’s records on the same machine.

Amounts are recorded in **Omani rials (OMR)** with three decimal places. Inventory uses **first in, first out (FIFO)** costing.

[Daily use](#daily-use) · [Features](#features) · [Document numbering](#document-numbering) · [Architecture](#architecture) · [Developer setup](#developer-setup) · [Backups and recovery](#backups-and-recovery) · [Troubleshooting](#troubleshooting)

## Daily use

These instructions assume the desktop application is already installed and configured.

- **Start** — Double-click **AutoGarage** on the desktop. Sign in with the configured administrator account at [https://localhost:7247/login](https://localhost:7247/login).
- **Reopen** — If you closed the browser, double-click the shortcut again. The running tray application opens a new browser window or tab.
- **Keep backups running** — Closing the browser leaves the server running. Scheduled backups require the PC to be awake and the server to be running.
- **Stop** — Save pending work and wait for active backups to finish. Open the car icon in the Windows notification area and select **Stop AutoGarage**.

> After stopping AutoGarage, use the desktop shortcut to restart it. Refreshing an old browser tab cannot start the server.

## Features

| Area | What the administrator can do |
| --- | --- |
| Dashboard | Review sales and purchase trends, top products, recent transactions and stock alerts. |
| Product catalog | Manage categories, product codes, part names, car companies, units, barcodes, selling prices and VAT applicability. |
| Inventory | Check available quantities, trace stock movements, set minimum and reorder levels, and locate parts by store room, rack and shelf. |
| Purchasing | Record supplier purchases, quantities, costs and payments. Review outstanding supplier balances. |
| Sales and billing | Record sales, apply payments, review invoice revisions and generate printable PDF invoices and receipts. |
| Customers and vehicles | Maintain customer records, look up vehicles and review visit history. |
| Finance | Track expenses, receivables, payables, cash flow, profit and loss, and VAT summaries. |
| Reports | Export reports covering sales, purchases, stock, product performance, customers, suppliers and finances. |
| Settings | Manage company details, logo, invoice preferences, document sequences and backup schedules. |
| Data recovery | Restore supported soft-deleted records, verify encrypted backups and manage retention. |

### From purchase to sale

1. Create a product, assign its barcode and storage location, and set the selling price and stock thresholds.
2. Record a supplier purchase to bring stock into inventory. Record any payment against that purchase.
3. At checkout, find the item by barcode or product details. Add the customer and vehicle where applicable.
4. Complete the sale and record the amount paid. Generate the invoice or receipt PDF for printing.
5. Review remaining stock, outstanding payments and the financial impact in the dashboard and reports.

**FIFO example.** The shop buys three filters at OMR 2.000 each, then two at OMR 2.500 each. Selling four consumes the first three and one from the second batch. The cost of goods sold is OMR 8.500, leaving one filter valued at OMR 2.500.

## Document numbering

The automatic monthly numbering update in **20.8.1** uses the Windows date on the computer running the API. The examples below assume a three-digit minimum and no existing documents in the new month.

| Document | December 2026 | January 2027 |
| --- | --- | --- |
| Sales invoice | `INV-202612-001` | `INV-202701-001` |
| Purchase | `PUR-202612-001` | `PUR-202701-001` |

- For monthly numbering, enter the actual year and month digits in the prefix, such as `INV-202612-` or `PUR-202612-`. Save the sales and purchase settings separately.
- Standard monthly prefixes roll over when the next number is allocated. Other prefixes stay fixed. The configured minimum digit count is preserved.
- A backdated purchase uses the month of number allocation. Existing documents keep their original numbers.
- Retained records, including soft-deleted ones, count toward the sequence. A settings preview left open overnight may need a refresh.

Do not change the system clock or delete records to test rollover. Use the isolated numbering checks included with the update.

## Architecture

The installed application serves the React build and REST API from the same local HTTPS address. The browser communicates with the API, which handles authorization, business rules and database access.

| Component | Technology and responsibility |
| --- | --- |
| Frontend | React, JavaScript and Vite for the browser interface and production build |
| API | C#, .NET 8 and ASP.NET Core Web API for HTTP endpoints, authentication and application hosting |
| Application | Use cases, service interfaces, validation and data transfer objects |
| Domain | Business entities and inventory, billing and financial rules |
| Infrastructure | Entity Framework Core, SQL Server, PDF generation with QuestPDF, backup storage and encryption |
| Authentication | JWT bearer authentication and administrator authorization |
| Testing | xUnit for .NET tests and the Node.js test runner for frontend checks |

### Key directories

| Path | Contents |
| --- | --- |
| `src/AutoGarage.Api/` | Controllers, startup configuration and frontend hosting |
| `src/AutoGarage.Application/` | Application services, features and contracts |
| `src/AutoGarage.Domain/` | Domain entities and business rules |
| `src/AutoGarage.Infrastructure/` | Persistence, migrations, repositories and backup services |
| `autogarage-frontend/` | React source, tests and Vite configuration |
| `tests/AutoGarage.IntegrationTests/` | Backend integration and recovery tests |
| `tools/Build-AutoGarage.ps1` | Frontend checks, build and local release staging |

## Developer setup

Use a complete source checkout and a separate development environment. The 20.8.1 update ZIP requires an existing 20.7 or 20.8 installation and matching source. It cannot install the application on a blank PC.

### Prerequisites

- Windows and PowerShell for the desktop launcher, local backup services and deployment scripts
- .NET 8 SDK
- A local SQL Server instance. The project has been tested with SQL Server 2022 Express.
- Node.js and npm compatible with the frontend package and lockfile
- Local HTTPS configuration, an isolated database, a test administrator and separate backup storage for runtime testing

### Restore dependencies

Run these commands in PowerShell from the repository root.

```powershell
dotnet restore .\src\AutoGarage.Api\AutoGarage.Api.csproj
dotnet restore .\tests\AutoGarage.IntegrationTests\AutoGarage.IntegrationTests.csproj

Push-Location .\autogarage-frontend
try {
    npm.cmd ci
} finally {
    Pop-Location
}
```

### Configure the local environment

Before starting the API, check the configuration used by your checkout.

| Setting | Development requirement |
| --- | --- |
| `ConnectionStrings:AutoGarageDb` | Point to a dedicated local test database. Verify the target before applying migrations. |
| Authentication | Configure development JWT settings and a test administrator through the project’s private configuration. |
| Backup storage | Use isolated staging, catalog and recovery locations. Keep recovery keys separate from source control. |
| HTTPS | Configure the local certificate and verify the URL used by the selected launch profile. |

Use the project’s provisioning process to prepare the database schema and administrator. The build commands below do not provision SQL Server, create credentials or install a certificate.

### Build and test

Stop the development API before rebuilding. Run from the repository root.

```powershell
dotnet build .\src\AutoGarage.Api\AutoGarage.Api.csproj --no-restore
.\tools\Build-AutoGarage.ps1
```

The PowerShell script runs frontend tests, builds the React application and checks the generated assets. For frontend work with the development API already running, use the Vite development server.

```powershell
Set-Location .\autogarage-frontend
npm.cmd run dev
```

For backend integration tests, return to the repository root. Confirm that the test configuration targets disposable databases and isolated storage before running database or recovery tests.

```powershell
dotnet test .\tests\AutoGarage.IntegrationTests
```

To run only the backup-related tests, use the following filter.

```powershell
dotnet test .\tests\AutoGarage.IntegrationTests --filter "FullyQualifiedName~Backups"
```

### Stage a release

```powershell
.\tools\Build-AutoGarage.ps1 -Publish
```

The script stages the published API and built frontend under `%LOCALAPPDATA%\AutoGarage\Staging\web-<id>`. Check that `wwwroot/index.html` exists. Keep the staging folder private. Publishing creates a build for review and leaves the installed application unchanged.

Before replacing an installation, verify a fresh backup, finish active operations, stop the tray application and follow the instructions packaged with the matching release. Preserve the rollback files until the updated installation has passed its checks.

## API reference

The API uses both unversioned and versioned paths. Use the exact route shown in the OpenAPI document for your build.

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/api/auth/login` | Authenticate the administrator |
| GET | `/api/v1/dashboard/summary` | Read dashboard totals |
| GET | `/api/products` | Browse the product catalog |
| GET | `/api/purchases` | List purchases |
| GET | `/api/v1/stock-balances/low-stock` | Identify products running low |
| GET | `/api/v1/sales` | List sales |
| GET | `/api/v1/sales/{saleId}/invoice/pdf` | Generate an invoice PDF |
| GET | `/api/v1/sales/{saleId}/receipt/pdf` | Generate a receipt PDF |
| GET | `/api/v1/finance/profit-loss` | Review profit and loss |
| GET | `/api/backups` | Review backup history |

Use the `Authorization: Bearer <access-token>` header for protected requests. Refer to Swagger when enabled for request schemas, query parameters and response types. Keep live tokens out of documentation and screenshots.

## Backups and recovery

AutoGarage supports manual and scheduled SQL Server backups, AES-256-GCM encryption, integrity verification and retention controls.

- **After setup** — Create a backup, verify it and confirm that an authorized administrator can access the recovery material.
- **During operation** — Review the last successful backup and check that the server is running during the scheduled window. Keep a protected copy on a separate device.
- **Before maintenance** — Verify a recent backup and record its identifier. A rollback of application files does not undo database changes.
- **During recovery** — Database restoration uses a separate offline workflow with administrator authorization, integrity checks and exclusive database access. Confirm that the installed release supports the target database before proceeding.

Restoring a deleted product or customer is a record-level operation. Restoring a database can replace the entire shop history with an earlier snapshot. If recovery reports an unresolved journal or staging conflict, preserve the files for investigation.

## Troubleshooting

For installations that include the local launcher, run this status check under the usual Windows account.

```powershell
& "$env:LOCALAPPDATA\AutoGarage\LocalApp\Start.ps1" -Status
```

| Symptom | What to check |
| --- | --- |
| Browser cannot connect to localhost | Start AutoGarage from the desktop shortcut. Check for the tray icon and run the status command. |
| Port 7247 is occupied | Check for an existing AutoGarage instance or another local server before starting a second instance. |
| Login page opens but sign-in fails | Check the administrator configuration, database connectivity and Windows date and time. |
| No scheduled run recorded | Check whether the first scheduled time has passed and whether the PC and server were running. |
| Number preview shows the previous month | Refresh settings and check that the prefix matches the monthly format. |
| Stock appears lower than expected | Review the product’s purchase history, sales and stock movements for the same period. |
| Published UI is missing | Verify that the staged application contains `wwwroot/index.html` and its associated assets. |

## Repository hygiene

Keep real customer and vehicle data, invoices, database files, backup packages, signing keys, recovery keys, production configuration and diagnostic logs out of Git. Use sample records in screenshots and issue reports.

## License

AutoGarage is intended for proprietary distribution. Refer to the repository’s license and the applicable client agreement for usage and distribution rights. Third-party components retain their respective licenses.

## Author

**Mohammed Fayis Karivattath** · [LinkedIn](https://www.linkedin.com/in/fayis-kv/) · [Email](mailto:fayisdev30@gmail.com)
