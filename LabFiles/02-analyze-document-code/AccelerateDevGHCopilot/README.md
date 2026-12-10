# Library App

## Description

Library App is a .NET console application for basic library operations, including patron lookup and loan management.  
The solution uses a layered design:

- **Library.ApplicationCore** for domain models, interfaces, and business services.
- **Library.Infrastructure** for JSON-based data access repositories.
- **Library.Console** for configuration, dependency injection, and console interaction.
- **UnitTests** for automated testing of core behaviors.

Data is stored in JSON files and loaded through repository implementations.

## Project Structure

- `AccelerateDevGHCopilot/`
  - `README.md`
  - `src/`
    - `Library.ApplicationCore/`
      - `Entities/`
      - `Enums/`
      - `Interfaces/`
      - `Services/`
      - `Library.ApplicationCore.csproj`
    - `Library.Console/`
      - `appSettings.json`
      - `CommonActions.cs`
      - `ConsoleApp.cs`
      - `ConsoleState.cs`
      - `Program.cs`
      - `Json/`
      - `Library.Console.csproj`
    - `Library.Infrastructure/`
      - `Data/`
      - `Library.Infrastructure.csproj`
  - `tests/`
    - `UnitTests/`
      - `ApplicationCore/`
      - `LoanFactory.cs`
      - `PatronFactory.cs`
      - `UnitTests.csproj`

## Key Classes and Interfaces

- **Entities**
  - `Author`, `Book`, `BookItem`, `Loan`, `Patron`
- **Interfaces**
  - `IPatronRepository`, `ILoanRepository`
  - `IPatronService`, `ILoanService`
- **Services**
  - `PatronService`, `LoanService`
- **Infrastructure (Data Access)**
  - `JsonData` (loads/saves JSON and populates related entities)
  - `JsonPatronRepository` (patron queries/updates)
  - `JsonLoanRepository` (loan queries/updates)
- **Console**
  - `ConsoleApp` (main interaction workflow)
  - `Program` (dependency injection and startup)

## Usage

1. Ensure the .NET SDK is installed.
2. From the `AccelerateDevGHCopilot` folder, build the console project:

   ```bash
   dotnet build src/Library.Console/Library.Console.csproj
   ```

3. Run the application:

   ```bash
   dotnet run --project src/Library.Console/Library.Console.csproj
   ```

4. Run unit tests:

   ```bash
   dotnet test tests/UnitTests/UnitTests.csproj
   ```

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.