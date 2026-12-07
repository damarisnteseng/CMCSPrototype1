# # CMCS Prototype (Contract Monthly Claim System)

A Windows desktop **UI prototype** (WPF, C#, .NET 8) for a system where university contract lecturers submit monthly claims and coordinators and managers verify and approve them.

> **Prototype only.** This project demonstrates the screens and workflow. There is no database and no real claim processing: buttons show a "prototype only" message box.

## Screens

| Screen | Purpose |
|---|---|
| Main window | Entry point and navigation |
| Lecturer dashboard | Lecturer's home screen |
| Submit Claim | Form to submit a claim and choose a supporting file |
| Claim Status | Track the status of submitted claims |
| Coordinator dashboard | Coordinator's home screen |
| Verify Claims | View pending claims; approve or reject |
| Manager dashboard | Manager's home screen |
| Approve Claims | Final approval or rejection; view reports |

## Workflow

Lecturer submits a claim -> Coordinator verifies -> Manager approves or rejects.

## Tech stack

- C# / WPF (XAML)
- .NET 8 (`net8.0-windows`)

## Running it

1. Install Windows with Visual Studio 2022 and the ".NET desktop development" workload.
2. Clone: `git clone https://github.com/st10445279/CMCSPrototype1.git`
3. Open `CMCSPrototype1.sln` and press F5.

## Limitations / next steps

- No data storage; all actions are simulated.
- No login or role enforcement.
- A REST API (ASP.NET Core + EF Core) is planned as the backend.

## License

See `LICENSE.txt`.
