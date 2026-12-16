# CafePOS

Kassensystem für ein Café als **WPF-Desktop-Anwendung** in **C# / .NET 9**.
Schwerpunkt des Projekts: saubere Trennung von Oberfläche und Logik nach dem **MVVM-Muster**, Datenbindung und eine klare Navigation zwischen den Ansichten.

![Startbildschirm](docs/start.png)

## Funktionen

- **Rollenbasierter Zugang** – Login für *Chef* und *Mitarbeiter*, eigener Bereich für Kunden
- **Kundenbereich** – Artikel aus der Speisekarte auswählen und eine Bestellung aufgeben
- **Speisekarte** – Artikel anzeigen und als JSON-Datei speichern bzw. laden
- **Bestellverwaltung** – Belege anzeigen, öffnen, löschen und den Belegordner direkt aufrufen
- **Belege** – jede Bestellung wird als JSON-Datei gespeichert

## Screenshots

| Hauptmenü | Bestellung |
|---|---|
| ![Hauptmenü](docs/mainmenu.png) | ![Bestellung](docs/order.png) |

## Architektur

Die Lösung besteht aus zwei Projekten:

| Projekt | Aufgabe |
|---|---|
| `CafePOS.Domain` | Modelle (`Artikel`, `Beleg`, `Bestellposition`, `Benutzer`, `Rolle`) und Services für Speisekarte und Belege |
| `CafePOS.Wpf` | Views (XAML), ViewModels, Commands und Navigation |

- **MVVM** mit eigener `ObservableObject`-Basisklasse und `RelayCommand`
- **NavigationService** – ein `ShellWindow` zeigt jeweils das aktive ViewModel an
- **Persistenz** – JSON-Dateien über `System.Text.Json` unter `%LOCALAPPDATA%\CafePOS\` (`Config\speisekarte.json`, `Belege\beleg_*.json`)

```text
CafePOS/
├── CafePOS.Domain/
│   ├── Models/
│   └── Services/
├── CafePOS.Wpf/
│   ├── Commands/
│   ├── Services/
│   ├── ViewModels/
│   └── Views/
└── docs/            # Screenshots
```

## Technologien

C# · .NET 9 · WPF (XAML) · MVVM · System.Text.Json

## Starten

**Voraussetzungen:** Windows, .NET 9 SDK, Visual Studio 2022

1. Repository klonen und `CafePOS.sln` in Visual Studio öffnen
2. `CafePOS.Wpf` als Startprojekt festlegen
3. Mit **F5** starten

**Demo-Zugänge** (nur Testdaten):

| Rolle | Login | Passwort |
|---|---|---|
| Chef | `vlado` | `vlado` |
| Mitarbeiter | `anna` | `pass123` |

## Bekannte Einschränkungen

Das Projekt entstand als Lernprojekt. Bewusst vereinfacht sind:

- Benutzer sind fest im Code hinterlegt, Passwörter werden im Klartext verglichen
- Speicherung in lokalen JSON-Dateien statt in einer Datenbank
- Keine automatisierten Tests

## Mögliche Erweiterungen

- Datenbank (z. B. SQLite mit Entity Framework Core)
- Passwort-Hashing und Benutzerverwaltung
- Unit-Tests für ViewModels und Services
