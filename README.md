# Banking System (WinForms)

A desktop banking application built with **C# and Windows Forms (.NET 8)**, created
as a university software-development project. It demonstrates a multi-screen
desktop UI and basic banking workflows.

## Features
- **Login screen** — user authentication entry point
- **Home dashboard** — main menu after login
- **Send Money** — transfer funds between accounts
- **Get a Loan** — loan request screen

## Tech stack
- C# / .NET 8 (`net8.0-windows`)
- Windows Forms (`WinExe`)

## Project layout
```
WinFormsMasterBank/
├── Program.cs            # entry point (launches LoginForm)
└── Forms/
    ├── LoginForm.cs
    ├── HomeForm.cs
    ├── SendMoneyForm.cs
    └── GetALoanForm.cs
```

## Run it
```bash
cd WinFormsMasterBank
dotnet run
```
(Requires the .NET 8 SDK on Windows.)

## Known limitations / next steps
This is an educational project. Things I'd improve for production:
- The login uses a hard-coded demo credential — replace with a real user store
  and hashed passwords.
- Add a persistent data layer (currently UI-focused) so balances, transfers and
  loans are stored.
- Input validation and unit tests.

## Author
**Shukufe Mammadli**
