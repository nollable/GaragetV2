<a id="readme-top"></a>

<div align="center">

# Garage 2.0

**Ett parkeringsgarage i konsolen, byggt i C#**

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-2.9.3-5E1F87)

[Kom igång](#kom-igång) · [Menyval](#menyval) · [Klassmodell](#fordonstyper-och-klassmodell) · [Tester](#tester) · [Arkitektur](#arkitektur)

</div>

En konsolapplikation som simulerar ett parkeringsgarage: parkera, hämta ut, lista och sök bland bilar, motorcyklar, bussar, båtar och flygplan. Det är övning 5 i .NET-utbildningen hos Lexicon.

Det här är version 2. Arrayerna är utbytta mot `List`, och eftersom koden redan var byggd för att kunna refaktoreras gick bytet smidigt. Generics kommer i version 3. Version 1 finns i [GaragetV1](https://github.com/nollable/GaragetV1).

<details>
<summary><b>Innehåll</b></summary>

- [Funktioner](#funktioner)
- [Teknik](#teknik)
- [Kom igång](#kom-igång)
- [Fordonstyper och klassmodell](#fordonstyper-och-klassmodell)
- [Menyval](#menyval)
- [Testfordon](#testfordon)
- [Validering](#validering)
- [Regler i garaget](#regler-i-garaget)
- [Tester](#tester)
- [Arkitektur](#arkitektur)
- [Projektstruktur](#projektstruktur)
- [Designval](#designval)

</details>

## Funktioner

- Skapa ett garage med valfri storlek vid start, eller ett nytt via menyn
- Parkera fordon via en undermeny för varje fordonstyp
- Hämta ut fordon via registreringsnummer
- Lista alla parkerade fordon
- Lista vilka fordonstyper som står i garaget och hur många av varje
- Hitta ett fordon via registreringsnummer (`ABC123`, `abc123` och `AbC123` fungerar)
- Sök med fritext i alla egenskaper, även fordonsspecifika (till exempel hittar "500" en motorcykel med 500 cc)
- Sök på en eller flera egenskaper i kombination, till exempel alla svarta fordon med fyra hjul
- Fyll garaget med testfordon
- Färgad feedback: grönt när något gick bra, rött vid fel, gult vid varningar
- Robust inmatning: programmet frågar igen vid felaktig input i stället för att krascha

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Teknik

| Del | Val | Version |
|---|---|---|
| Ramverk | .NET | 10 (`net10.0`) |
| Språk | C# | |
| Testramverk | xUnit | 2.9.3 |
| Testrunner | xunit.runner.visualstudio | 3.1.4 |
| Test-SDK | Microsoft.NET.Test.Sdk | 17.14.1 |
| Kodtäckning | coverlet.collector | 6.0.4 |

Ingen databas och inga externa paket i själva programmet. Allt ligger i minnet.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Kom igång

**Krav:** [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/nollable/GaragetV2.git
cd GaragetV2
dotnet run --project Ovning_5_Garaget
```

Programmet frågar först hur många platser garaget ska ha (1–1000). Sedan visas huvudmenyn.

> [!TIP]
> Vill du testa direkt utan att knappa in fordon? Välj `7` i menyn så fylls garaget med tio färdiga [testfordon](#testfordon).

> [!NOTE]
> Garaget sparas inte någonstans. När programmet avslutas är alla fordon borta.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Fordonstyper och klassmodell

| Typ | Egna egenskaper |
|---|---|
| `Car` | Bränsle, biltyp (`Sedan`, `Kombi`, `Halvkombi`, `Suv`, `Cab`) |
| `Motorcycle` | Cylindervolym, motorcykeltyp (`Sport`, `Naked`, `Touring`, `Cruiser`, `Enduro`) |
| `Bus` | Antal säten |
| `Boat` | Längd |
| `Airplane` | Antal motorer |

Alla fordon har registreringsnummer, färg, märke och antal hjul. De gemensamma delarna ligger i den abstrakta basklassen `Vehicle`, och varje fordonstyp är en egen subklass.

```mermaid
classDiagram
    direction LR
    IVehicle <|.. Vehicle
    Vehicle <|-- Car
    Vehicle <|-- Motorcycle
    Vehicle <|-- Bus
    Vehicle <|-- Boat
    Vehicle <|-- Airplane
    Garage o-- "0..Capacity" IVehicle
    GarageHandler --> Garage
```

<details>
<summary><b>Fullständigt klassdiagram med alla fält</b></summary>

```mermaid
classDiagram
    class IVehicle {
        <<interface>>
        +string RegNumber
        +string Color
        +int Wheels
        +string Brand
        +Matches(string searchTerm) bool
    }
    class Vehicle {
        <<abstract>>
        +string RegNumber
        +string Color
        +int Wheels
        +string Brand
        +Matches(string searchTerm) bool
        +ToString() string
    }
    class Car {
        +string FuelType
        +CarType Type
    }
    class Motorcycle {
        +int CylinderVolume
        +MotorcycleType Type
    }
    class Bus {
        +int NumberOfSeats
    }
    class Boat {
        +double Length
    }
    class Airplane {
        +int NumberOfEngines
    }
    class CarType {
        <<enumeration>>
        Sedan
        Kombi
        Halvkombi
        Suv
        Cab
    }
    class MotorcycleType {
        <<enumeration>>
        Sport
        Naked
        Touring
        Cruiser
        Enduro
    }
    class Garage {
        -List~IVehicle~ _vehicles
        +int Capacity
        +int Count
        +bool IsFull
        +Park(IVehicle vehicle) bool
        +Remove(string regNumber) bool
        +GetAllVehicles() List~IVehicle~
        +FindByRegNumber(string regNumber) IVehicle?
    }
    class GarageHandler {
        -Garage _garage
        +Park(IVehicle vehicle) bool
        +Remove(string regNumber) bool
        +FindByRegNumber(string regNumber) IVehicle?
        +CountByType(string typeName) int
        +GetTypeCounts() List~TypeCount~
        +Search(string searchTerm) List~IVehicle~
        +SearchByProperties(color, wheels, brand, type) List~IVehicle~
    }
    class TypeCount {
        <<record>>
        +string TypeName
        +int Count
    }

    IVehicle <|.. Vehicle
    Vehicle <|-- Car
    Vehicle <|-- Motorcycle
    Vehicle <|-- Bus
    Vehicle <|-- Boat
    Vehicle <|-- Airplane
    Car --> CarType
    Motorcycle --> MotorcycleType
    Garage o-- IVehicle
    GarageHandler --> Garage
    GarageHandler ..> TypeCount
```

</details>

| Relation | Typ | Beskrivning |
|---|---|---|
| `Vehicle` → `IVehicle` | Implementerar | Basklassen uppfyller interfacet |
| `Car`, `Motorcycle`, `Bus`, `Boat`, `Airplane` → `Vehicle` | Ärver | En subklass per fordonstyp |
| `Garage` → `IVehicle` | Innehåller | En privat `List<IVehicle>`, max `Capacity` fordon |
| `GarageHandler` → `Garage` | Äger | Skapar garaget i sin konstruktor |
| `GarageHandler` → `TypeCount` | Returnerar | Ett `TypeCount` per fordonstyp i `GetTypeCounts()` |

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Menyval

Huvudmenyn visar hur många platser som är upptagna, till exempel `=== Garaget (3/10 platser) ===`.

| Val | Vad som händer | Metod i `MainMenu` |
|---|---|---|
| `1` | Lista alla fordon | `ListAllVehicles()` |
| `2` | Lista fordonstyper och antal | `ListVehicleTypes()` |
| `3` | Parkera fordon (undermeny: bil, motorcykel, buss, båt, flygplan) | `ParkVehicle()` |
| `4` | Hämta ut fordon via regnummer | `RemoveVehicle()` |
| `5` | Hitta fordon via regnummer | `FindVehicle()` |
| `6` | Sök fordon (undermeny: fritext eller egenskaper) | `SearchVehicles()` |
| `7` | Fyll garaget med testfordon | `PopulateGarage()` |
| `8` | Skapa nytt garage | `CreateNewGarage()` |
| `0` | Avsluta | |

**Sök på egenskaper** (val `6`, sedan `2`) frågar efter färg, antal hjul, märke och typ. Lämna ett fält tomt så hoppas det över. Typen skrivs som klassnamnet: `Car`, `Motorcycle`, `Bus`, `Boat` eller `Airplane` (stora eller små bokstäver spelar ingen roll).

> [!WARNING]
> Val `8` ersätter hela garaget. Alla fordon i det nuvarande garaget försvinner.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Testfordon

Val `7` försöker parkera tio färdiga fordon. Får inte alla plats, eller finns regnumret redan, skrivs en gul varning ut med hur många som inte kom in.

<details>
<summary><b>Alla testfordon</b> <code>PopulateGarage()</code></summary>

| Typ | Regnummer | Färg | Märke | Hjul | Övrigt |
|---|---|---|---|---|---|
| `Car` | ABC123 | Röd | Volvo | 4 | Bensin, Kombi |
| `Car` | ABC321 | Lila | Ford | 4 | Bensin, Sedan |
| `Car` | ATR123 | Vit | Tesla | 4 | El, Suv |
| `Car` | PPC123 | Röd | SAAB | 4 | Diesel, Cab |
| `Car` | WKA727 | Svart | Volvo | 4 | Bensin, Sedan |
| `Bus` | BUS001 | Gul | Scania | 6 | 50 säten |
| `Bus` | BSS001 | Blå | Volvo | 10 | 50 säten |
| `Motorcycle` | EXC500 | Orange | KTM | 2 | 500 cc, Enduro |
| `Boat` | BTA125 | Vit | Flipper | 0 | 12,5 m |
| `Airplane` | FLY747 | Vit | Boeing | 18 | 4 motorer |

</details>

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Validering

All inmatning går via `ConsoleInput`. Varje metod frågar igen tills svaret är giltigt, så programmet kraschar inte på dålig input.

**Registreringsnummer** valideras i `RegNumberValidation` med regex:

```
^[A-Z]{3}[0-9]{2}[A-Z0-9]$
```

Alltså tre bokstäver, två siffror och sist en siffra eller bokstav. Mellanslag runt om tas bort och allt görs till versaler innan kontrollen, så `  abc123  ` blir `ABC123`. Å, Ä och Ö godkänns inte.

**Tillåtna värden** vid inmatning:

| Fält | Tillåtet |
|---|---|
| Antal platser i garaget | 1–1000 |
| Antal hjul | 0–50 |
| Färg, märke, bränsle | Får inte vara tomt |
| Cylindervolym (motorcykel) | 50–3000 cc |
| Antal säten (buss) | 1–200 |
| Längd (båt) | 1–500 meter, med komma eller punkt |
| Antal motorer (flygplan) | 1–8 |

> [!NOTE]
> Konstruktorn i `Vehicle` validerar också regnumret och kastar `ArgumentException` om det är fel. Menyn stoppar felaktiga regnummer redan vid inmatningen, så det händer bara om man skapar fordon direkt i koden, till exempel i ett test.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Regler i garaget

- **Fullt är fullt.** `Garage.Park` returnerar `false` när `Count >= Capacity`. Menyn kollar det redan innan du börjar fylla i fordonet.
- **Inga dubbletter.** Två fordon kan inte ha samma regnummer, oavsett stora eller små bokstäver. Menyn stoppar direkt efter att regnumret matats in.
- **Garaget måste ha minst en plats.** `new Garage(0)` kastar `ArgumentOutOfRangeException`.
- **Fritextsökning:** regnumret matchar på delar (`ABC` hittar `ABC123`), övriga fält måste matcha helt. Stora och små bokstäver spelar ingen roll.
- **Fordonstyper och antal** listas i den ordning typerna först parkerades.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Tester

```bash
dotnet test
```

18 testmetoder och 31 testfall totalt (en `[Theory]` körs en gång per `[InlineData]`-rad).

| Testklass | Vad som testas |
|---|---|
| `GarageTests` | Parkera med ledig plats, fullt garage, dubbla regnummer (skiftlägesokänsligt), hämta ut och att kapacitet 0 kastar |
| `GarageHandlerTests` | `SearchByProperties` med en eller flera egenskaper, inga kriterier och ingen träff, samt `GetTypeCounts` och ordningen på typerna |
| `RegNumberValidationTests` | 4 giltiga och 10 ogiltiga regnummer, bland annat tomt, `null`, för kort, för långt och `ÅBC123` |
| `VehicleTests` | Ogiltigt regnummer kastar, regnumret normaliseras, sökning på färg med annat skiftläge, motorcykelns cylindervolym och båtens längd med komma eller punkt |

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Arkitektur

Lösningen består av två projekt. Testprojektet refererar till huvudprojektet.

```mermaid
flowchart LR
    subgraph Ovning_5_Garaget
        Program --> MainMenu
        MainMenu --> GarageHandler
        MainMenu --> ConsoleInput
        MainMenu --> ConsoleOutput
        GarageHandler --> Garage
        GarageHandler --> RegNumberValidation
        ConsoleInput --> RegNumberValidation
        Garage --> IVehicle["IVehicle / Vehicle"]
        IVehicle --> RegNumberValidation
    end
    Tests["Ovning_5_Garaget.Tests"] -.-> Ovning_5_Garaget
```

Menyn pratar aldrig direkt med `Garage`. Allt går via `GarageHandler`.

### Så går det till att parkera ett fordon

```mermaid
sequenceDiagram
    autonumber
    actor A as Användare
    participant M as MainMenu
    participant I as ConsoleInput
    participant H as GarageHandler
    participant G as Garage

    A->>M: Väljer 3 (ParkVehicle)
    M->>H: Count >= Capacity?
    H-->>M: false, det finns plats
    M->>I: ReadInt("Välj fordonstyp (1-5): ")
    I-->>M: fordonstyp
    M->>I: ReadRegNumber("Regnummer: ")
    Note over I: Frågar igen tills<br/>RegNumberValidation.IsValid
    I-->>M: normaliserat regnummer
    M->>H: FindByRegNumber(regNumber)
    H->>G: FindByRegNumber(Normalize(regNumber))
    G-->>H: IVehicle?
    H-->>M: IVehicle?

    alt Regnumret är ledigt (null)
        rect rgba(46, 160, 67, 0.2)
            M->>I: ReadString / ReadInt för övriga fält
            I-->>M: färg, märke, hjul, typspecifika värden
            M->>H: Park(vehicle)
            H->>G: Park(vehicle)
            G-->>H: true
            H-->>M: true
            M-->>A: WriteSuccess("Fordonet parkerades: ...")
        end
    else Regnumret finns redan
        rect rgba(219, 109, 40, 0.2)
            M-->>A: WriteError("Ett fordon med regnummer ... finns redan i garaget.")
        end
    end
```

Är garaget fullt redan i steg 2 stoppar `ParkVehicle()` direkt med `WriteError("Garaget är fullt.")`. Programmet har ingen try/catch, så det finns ingen röd felgren: fel input fångas av `ConsoleInput` innan något skapas.

| Symbol | Betyder |
|---|---|
| Heldragen pil `->>` | Anrop |
| Streckad pil `-->>` | Svar |
| Grön ruta | Lyckat, fordonet parkeras |
| Orange ruta | Användarfel, fordonet parkeras inte |
| `alt` / `else` | Fungerar som if/else: bara en av rutorna händer |

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Projektstruktur

```
GaragetV2/
├── Ovning_5_Garaget.slnx
├── Ovning_5_Garaget/
│   ├── Program.cs      Startpunkt, skapar MainMenu och kör Run()
│   ├── Garages/        Garage, själva samlingen av fordon
│   ├── Handlers/       GarageHandler och TypeCount
│   ├── UI/             MainMenu, ConsoleInput, ConsoleOutput
│   ├── Validation/     RegNumberValidation
│   └── Vehicles/       IVehicle, Vehicle, subklasserna och enums
└── Ovning_5_Garaget.Tests/
                        Tester för garage, handler, fordon och validering
```

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

## Designval

- **`GarageHandler` som mellanlager.** Menyn pratar bara med handlern, aldrig direkt med garaget.
- **Abstrakt basklass.** `Vehicle` har de gemensamma egenskaperna och varje fordonstyp är en subklass.
- **Polymorfism i sökningen.** Varje fordon har en egen `Matches`-metod som först anropar basklassens och sedan lägger till sina egna fält. Därför hittar "500" en motorcykel utan att handlern behöver veta vad en motorcykel är.
- **Listan är privat.** `Garage` lagrar fordonen i en privat `List<IVehicle>` och `GetAllVehicles()` returnerar en kopia, så ingen utanför kan ändra garagets lista.
- **Nästan ingen LINQ.** Samlingen hanteras med vanliga loopar. Enda undantaget är `FirstOrDefault` i `Garage.Remove`. Egna generiska klasser kommer i version 3.
- **Regnummer i ett enda format.** De valideras med regex och normaliseras till versaler, både vid inmatning och i `Vehicle`-konstruktorn.
- **All konsol-I/O på ett ställe.** Färgad utskrift ligger i `ConsoleOutput` och all inmatning i `ConsoleInput`.

<p align="right"><a href="#readme-top">Till toppen ↑</a></p>

---

README skriven med hjälp av AI utifrån projektets kod, granskad av mig.
