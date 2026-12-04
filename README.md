# Geek-Accounting

Geek-Accounting is a standalone ledger. One deployment holds many books. OrderStack Catering, Geek Receptionist, and Geek-POS call it over HTTP. They do not reference this repository's projects, types, or packages.

This service is adapted from the [AccountGo](https://github.com/AccountGo/accountgo) API. AccountGo is copyright Marvin Perez and the AccountGo contributors and is licensed under the GNU Affero General Public License, version 3 only. This repository keeps that license. See `LICENSE` and `NOTICE`.

The deployed process is the API in `src/Api`. The AccountGo React application is not part of this project. AccountGo, AccountGo Cloud, and the AccountGo logos are trademarks of Marvin Perez and are not the name of this service.

## Caller interface

A caller uses a Book, an Account, a Transaction, and a Split.

- One book is one client and maps to one company.
- A transaction maps to a journal entry. A split maps to a general-ledger line.
- The splits balance, or the post fails.
- Amounts are integers in minor units, with an ISO 4217 currency code on the book.
- A posted transaction stays posted. A void or a refund is a reversing transaction. Each reversed line names its own amount.
- Creating a book inserts the chart. Callers post to a role, and this service resolves the role to the account in that book.

That interface is the adaptation in progress. The AccountGo API is the code this service starts from. Catering keeps the invoice, the customer, the credit note, and the tax-exempt certificate.

## Run the API

```bash
dotnet run --project src/Api/Api.csproj
```

PostgreSQL is the database for this service.
