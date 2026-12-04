<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="SSIS and SSRS. Copy a customer table with SSIS, report on it with SSRS." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  A small Microsoft BI exercise in two Visual Studio projects. An SQL Server Integration Services (SSIS) package copies a customer table from one database into a backup table in another, and an SQL Server Reporting Services (SSRS) report lists those customers.
</p>

<p align="center">
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-SSIS%20%C2%B7%20SSRS-15181c?style=flat-square">
  <img alt="Visual Studio" src="https://img.shields.io/badge/Visual%20Studio-SSDT-15181c?style=flat-square">
  <img alt="ETL" src="https://img.shields.io/badge/ETL-ADO.NET-b91c1c?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

## How the data moves

```mermaid
flowchart LR
    A[("I036<br/>dbo.mis_Customer")] -->|SSIS data flow<br/>ADO.NET source to destination| B[("I035<br/>CustomerBackup")]
    A -->|SSRS dataset| R["Customer Report<br/>Id, Name, Email, Age, Address"]
```

**SSIS package** ([`Package.dtsx`](<Integration Services Project2/Integration Services Project2/Package.dtsx>))

- One Data Flow Task with an ADO.NET source and an ADO.NET destination.
- Source: `dbo.mis_Customer` in database `I036`.
- Destination: `CustomerBackup` in database `I035`, written with bulk insert where possible.
- Columns: `Id`, `Name`, `Email`, `Age` and `Address`, mapped one to one with no transformation in between.

**SSRS report** ([`Report1.rdl`](<Report ProjectI036/Report ProjectI036/Report1.rdl>))

- Shared data source `SDS1`, pointing at database `I036` on `localhost`.
- Dataset query: `SELECT Id, Name, Email, Age, Address FROM [dbo].[mis_Customer]`.
- A table titled **Customer Report** with one row per customer.

## Open and run it

You need Visual Studio with SQL Server Data Tools (the Integration Services and Reporting Services project extensions) and a local SQL Server.

1. Create the databases `I035` and `I036`. In `I036`, create `dbo.mis_Customer` with the columns `Id`, `Name`, `Email`, `Age` and `Address`, and add some rows. In `I035`, create an empty `CustomerBackup` table with the same columns.
2. Open `Integration Services Project2/Integration Services Project2.sln`, point the two connection managers at your server and login, and run the package. The rows are copied into `CustomerBackup`.
3. Open `Report ProjectI036/Report ProjectI036.sln`, check the `SDS1` data source, and preview `Report1.rdl`.

The connection strings in the projects use `localhost`; update them for your own server.

## License

[MIT](LICENSE)
