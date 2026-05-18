# Partitioning and Boundary Value Analysis

## Generelle testregler

| Datatype | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Uniqueidentifier` | Gyldig GUID | `null`, `Guid.Empty`, duplicate PK, ikke-eksisterende FK | `Guid.NewGuid()`, `00000000-0000-0000-0000-000000000000`, duplicate ID |
| `int` | Positiv værdi / eksisterende FK | `0`, negativ værdi, ikke-eksisterende FK | `-1`, `0`, `1`, `int.MaxValue` |
| `nvarchar(255)` | 1-255 tegn | `null`, tom tekst, over 255 tegn | `0`, `1`, `255`, `256` tegn |
| `nvarchar(max)` | Tekst, tom tekst eller lang tekst afhængigt af krav | `null` hvis feltet er required | `0`, `1`, lang tekst |
| `datetimeoffset(7)` | Gyldig dato og tid | `null`, ugyldigt datoformat, forkert tidsrækkefølge | `now`, `+1 minut`, `-1 minut` |
| `decimal(18,2)` | `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler  | `-0,01`, `0,00`, `0,01`, `999999,99` |
| `bool` | `true` eller `false` | `null` hvis feltet er required | `true`, `false` |
| `Enum` | En af de definerede enum-værdier | `null`, tom værdi, ukendt værdi | Første enum-værdi, sidste enum-værdi, ugyldig værdi |

---

## dbo.Bookings

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `nodeId` | Eksisterende `cmsMember.nodeId` | Ikke-eksisterende member, `0`, negativ værdi | `-1`, `0`, `1`, eksisterende member ID |
| `CreatedOn` | Gyldig oprettelsesdato | `null`, ugyldigt datoformat | `now`, meget gammel dato |
| `UpdatedOn` | Samme eller senere end `CreatedOn` | Tidligere end `CreatedOn` | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min` |
| `Start_Date` | Gyldig startdato | `null`, efter `End_Date` | `End_Date - 1 min`, samme som `End_Date`, `End_Date + 1 min` |
| `End_Date` | Senere end `Start_Date` | Før eller samme som `Start_Date` | `Start_Date + 1 min`, `Start_Date`, `Start_Date - 1 min` |
| `Status` | `Pending`, `Cancel`, `Approved`, `Propose`, `Completed` | `null`, tom værdi, ukendt status | Første værdi: `Pending`, sidste værdi: `Completed`, ugyldig værdi |

---

## dbo.Orders

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `BookingId` | Eksisterende `Bookings.Id` | Ikke-eksisterende booking, `null`, `Guid.Empty` | Eksisterende booking ID, random GUID, `Guid.Empty` |
| `PhotoPackageId` | Eksisterende `PhotoPackages.Id` | Ikke-eksisterende photo package, `null`, `Guid.Empty` | Eksisterende package ID, random GUID, `Guid.Empty` |
| `CreatedOn` | Gyldig dato og tid | `null`, ugyldigt datoformat | `now`, `+1 minut`, `-1 minut` |
| `UpdatedOn` | Samme eller senere end `CreatedOn` | Tidligere end `CreatedOn` | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min` |
| `Comment` | `null`, tom tekst eller gyldig kommentar | For lang tekst hvis systemet har max-limit | `0` tegn, `1` tegn, lang tekst |

---

## dbo.Payments

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `OrderId` | Eksisterende `Orders.Id` | Ikke-eksisterende order, `null`, `Guid.Empty` | Eksisterende order ID, random GUID, `Guid.Empty` |
| `CreatedOn` | Gyldig dato og tid | `null`, ugyldigt datoformat | `now`, gammel dato |
| `UpdatedOn` | Samme eller senere end `CreatedOn` | Tidligere end `CreatedOn` | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min` |
| `Paid` | `true` eller `false` | `null` hvis feltet er required | `true`, `false` |
| `Status` | `Confirmed`, `Unconfirmed`, `Pending` | `null`, tom værdi, ukendt status | Første værdi: `Confirmed`, sidste værdi: `Pending`, ugyldig værdi |
| `TotalPrice` | `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler | `-0,01`, `0,00`, `0,01`, `999999,99` |

---

## dbo.Photos

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `AlbumId` | Eksisterende `Albums.Id` | Ikke-eksisterende album, `null`, `Guid.Empty` | Eksisterende album ID, random GUID, `Guid.Empty` |
| `Name` | Gyldigt filnavn eller billednavn | `null` hvis required, tom tekst, ugyldige tegn | `0` tegn, `1` tegn, lang tekst |
| `CreatedOn` | Gyldig dato og tid | `null`, ugyldigt datoformat | `now`, gammel dato |
| `UpdatedOn` | Samme eller senere end `CreatedOn` | Tidligere end `CreatedOn` | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min` |
| `Link` | Gyldig URL eller filsti | Tom/null hvis required, ugyldig URL | Tom tekst, gyldig URL, meget lang URL |

---

## dbo.Albums

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `OrderId` | Eksisterende `Orders.Id` | Ikke-eksisterende order, `null`, `Guid.Empty` | Eksisterende order ID, random GUID, `Guid.Empty` |
| `Name` | Gyldigt albumnavn | `null` hvis required, tom tekst | `0` tegn, `1` tegn, lang tekst |
| `CreatedOn` | Gyldig dato og tid | `null`, ugyldigt datoformat | `now`, gammel dato |
| `UpdatedOn` | Samme eller senere end `CreatedOn` | Tidligere end `CreatedOn` | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min` |

---

## dbo.EventTypes

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `Name` | Gyldigt eventnavn, fx `Wedding`, `Birthday`, `Corporate` | `null`, tom tekst, over 255 tegn, duplicate hvis navnet skal være unikt | `0` tegn, `1` tegn, `255` tegn, `256` tegn |

---

## dbo.PhotoPackages

| Field | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Id` | Gyldig unik GUID | `null`, `Guid.Empty`, duplicate ID | Ny GUID, duplicate GUID, `Guid.Empty` |
| `EventTypeId` | Eksisterende `EventTypes.Id` | Ikke-eksisterende event type, `null`, `Guid.Empty` | Eksisterende event type ID, random GUID, `Guid.Empty` |
| `Name` | Gyldigt package-navn | `null`, tom tekst, over 255 tegn | `0` tegn, `1` tegn, `255` tegn, `256` tegn |
| `PhotoPrice` | `null`, `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler | `null`, `-0,01`, `0,00`, `0,01`, `999999,99` |
| `HourlyPrice` | `null`, `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler | `null`, `-0,01`, `0,00`, `0,01`, `999999,99` |
| `PhotoCount` | `0` eller positivt antal billeder | Negativ værdi | `-1`, `0`, `1`, max allowed count |

---

## Foreign Key Relations

| Relation | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| `Orders.BookingId -> Bookings.Id` | Order oprettes med eksisterende booking | Order oprettes med ikke-eksisterende booking | Eksisterende `BookingId`, random GUID, `Guid.Empty` |
| `Payments.OrderId -> Orders.Id` | Payment oprettes med eksisterende order | Payment oprettes med ikke-eksisterende order | Eksisterende `OrderId`, random GUID, `Guid.Empty` |
| `Albums.OrderId -> Orders.Id` | Album oprettes med eksisterende order | Album oprettes med ikke-eksisterende order | Eksisterende `OrderId`, random GUID, `Guid.Empty` |
| `Photos.AlbumId -> Albums.Id` | Photo oprettes med eksisterende album | Photo oprettes med ikke-eksisterende album | Eksisterende `AlbumId`, random GUID, `Guid.Empty` |
| `Orders.PhotoPackageId -> PhotoPackages.Id` | Order oprettes med eksisterende photo package | Order oprettes med ikke-eksisterende photo package | Eksisterende `PhotoPackageId`, random GUID, `Guid.Empty` |
| `PhotoPackages.EventTypeId -> EventTypes.Id` | Photo package oprettes med eksisterende event type | Photo package oprettes med ikke-eksisterende event type | Eksisterende `EventTypeId`, random GUID, `Guid.Empty` |
| `Bookings.nodeId -> cmsMember.nodeId` | Booking oprettes med eksisterende member | Booking oprettes med ikke-eksisterende member | Eksisterende `nodeId`, `0`, `-1` |

---

## Cascade og Delete Tests

| Test case | Valid partition | Invalid partition | Boundary values |
|---|---|---|---|
| Delete `Booking` | Booking kan slettes hvis cascade/regler tillader det | Booking slettes selvom der findes afhængige orders uden korrekt cascade | Booking uden orders, booking med orders |
| Delete `Order` | Order kan slettes hvis afhængige payments/albums håndteres korrekt | Order slettes uden at håndtere payments/albums | Order uden payment, order med payment, order med album |
| Delete `Album` | Album kan slettes hvis photos håndteres korrekt | Album slettes uden at håndtere photos | Album uden photos, album med 1 photo, album med mange photos |
| Delete `EventType` | EventType kan slettes hvis ingen photo packages bruger den | EventType slettes selvom den bruges af photo packages | EventType uden packages, EventType med packages |
| Delete `PhotoPackage` | PhotoPackage kan slettes hvis ingen orders bruger den | PhotoPackage slettes selvom den bruges af orders | Package uden orders, package med orders |
