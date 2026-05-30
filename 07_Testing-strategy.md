# Partitioning and Boundary Value Analysis

## Generelle testregler

| Datatype            | Valid partition                                     | Invalid partition                                        | Boundary values                                                        |
| ------------------- | --------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Uniqueidentifier`  | Gyldig GUID                                         | `null`, `Guid.Empty`, duplicate PK, ikke-eksisterende FK | `Guid.NewGuid()`, `00000000-0000-0000-0000-000000000000`, duplicate ID |
| `int`               | Positiv værdi / eksisterende FK                     | `0`, negativ værdi, ikke-eksisterende FK                 | `-1`, `0`, `1`, `int.MaxValue`                                         |
| `nvarchar(255)`     | 1-255 tegn                                          | `null`, tom tekst, over 255 tegn                         | `0`, `1`, `255`, `256` tegn                                            |
| `nvarchar(max)`     | Tekst, tom tekst eller lang tekst afhængigt af krav | `null` hvis feltet er required                           | `0`, `1`, lang tekst                                                   |
| `datetimeoffset(7)` | Gyldig dato og tid                                  | `null`, ugyldigt datoformat, forkert tidsrækkefølge      | `now`, `+1 minut`, `-1 minut`                                          |
| `decimal(18,2)`     | `0,00` eller positiv pris med 2 decimaler           | Negativ pris, tekst, mere end 2 decimaler                | `-0,01`, `0,00`, `0,01`, `999999,99`                                   |
| `bool`              | `true` eller `false`                                | `null` hvis feltet er required                           | `true`, `false`                                                        |
| `Enum`              | En af de definerede enum-værdier                    | `null`, tom værdi, ukendt værdi                          | Første enum-værdi, sidste enum-værdi, ugyldig værdi                    |

---

## dbo.Bookings

| Field        | Valid partition                                         | Invalid partition                            | Boundary values                                                   |
| ------------ | ------------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------- |
| `Id`         | Gyldig unik GUID                                        | `null`, `Guid.Empty`, duplicate ID           | Ny GUID, duplicate GUID, `Guid.Empty`                             |
| `nodeId`     | Eksisterende `cmsMember.nodeId`                         | Ikke-eksisterende member, `0`, negativ værdi | `-1`, `0`, `1`, eksisterende member ID                            |
| `CreatedOn`  | Gyldig oprettelsesdato                                  | `null`, ugyldigt datoformat                  | `now`, meget gammel dato                                          |
| `UpdatedOn`  | Samme eller senere end `CreatedOn`                      | Tidligere end `CreatedOn`                    | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min`             |
| `Start_Date` | Gyldig startdato                                        | `null`, efter `End_Date`                     | `End_Date - 1 min`, samme som `End_Date`, `End_Date + 1 min`      |
| `End_Date`   | Senere end `Start_Date`                                 | Før eller samme som `Start_Date`             | `Start_Date + 1 min`, `Start_Date`, `Start_Date - 1 min`          |
| `Status`     | `Pending`, `Cancel`, `Approved`, `Propose`, `Completed` | `null`, tom værdi, ukendt status             | Første værdi: `Pending`, sidste værdi: `Completed`, ugyldig værdi |

---

## dbo.Payments

| Field        | Valid partition                           | Invalid partition                             | Boundary values                                                   |
| ------------ | ----------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------- |
| `Id`         | Gyldig unik GUID                          | `null`, `Guid.Empty`, duplicate ID            | Ny GUID, duplicate GUID, `Guid.Empty`                             |
| `OrderId`    | Eksisterende `Orders.Id`                  | Ikke-eksisterende order, `null`, `Guid.Empty` | Eksisterende order ID, random GUID, `Guid.Empty`                  |
| `CreatedOn`  | Gyldig dato og tid                        | `null`, ugyldigt datoformat                   | `now`, gammel dato                                                |
| `UpdatedOn`  | Samme eller senere end `CreatedOn`        | Tidligere end `CreatedOn`                     | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min`             |
| `Paid`       | `true` eller `false`                      | `null` hvis feltet er required                | `true`, `false`                                                   |
| `Status`     | `Confirmed`, `Unconfirmed`, `Pending`     | `null`, tom værdi, ukendt status              | Første værdi: `Confirmed`, sidste værdi: `Pending`, ugyldig værdi |
| `TotalPrice` | `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler     | `-0,01`, `0,00`, `0,01`, `999999,99`                              |

---

## dbo.Photos / PhotoUploadDto

Photos kan have forskellige formater og formål, derfor kan det været relevant at definere typer af fotos:

### Photo formats and purposes

| File purpose                       |   Typical format | Store in Blob Storage? | Dokumentation                                                                                                                                                                  |
| ---------------------------------- | ---------------: | ---------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Original photo from camera         |   `RAW` / `.DNG` |               Optional | Adobe dokumenterer, at RAW indeholder ubehandlede billeddata, og at DNG er et arkivformat til raw files.**[Export photos from Lightroom Classic], [Camera Raw Documentation]** |
| Edited photo shown to customers    | `.jpg` / `.jpeg` |                **Yes** | Adobe dokumenterer, at JPEG eksporteres til online deling. Microsoft dokumenterer, at Blob Storage kan levere billeder til en browser.**[Azure Blob Storage Overview]**        |
| High-quality final image for print | `.tif` / `.tiff` |               Optional | Adobe dokumenterer, at TIFF kan eksporteres til print publication. **[Export photos from Lightroom Classic]**                                                                  |

[Export photos from Lightroom Classic]: https://helpx.adobe.com/lightroom-classic/help/exporting-photos-basic-workflow.html
[Camera Raw Documentation]: https://helpx.adobe.com/camera-raw/digital-negative.html
[Azure Blob Storage Overview]: https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview

### Typical JPEG file sizes from popular cameras

| Kameraproducent & Model | Megapixels (MP) | Pixel-opløsning | Direkte link til officiel kilde                                                                             |
| :---------------------- | :-------------- | :-------------- | :---------------------------------------------------------------------------------------------------------- |
| **Canon R6 Mark III**   | 32,3 MP         | 6960 × 4640 px  | [Canon R6 Manual](https://cam.start.canon/en/C022/manual/html/UG-11_Reference_0090.html)                    |
| **Nikon Z6 II**         | 24,3 MP         | 6048 × 4024 px  | [Nikon Z6 II Technical Notes](https://onlinemanual.nikonimglib.com/z7II_z6II/en/15_technical_notes_11.html) |
| **Sony Alpha 7 IV**     | 33,0 MP         | 7008 × 4672 px  | [Sony a7 IV Help Guide](https://helpguide.sony.net/ilc/2110/v1/en/contents/TP1000659393.html)               |
| **Fujifilm X-T5**       | 40,2 MP         | 7728 × 5152 px  | [Fujifilm X-T5 Guide](https://www.fujifilm-x.com/global/products/cameras/x-t5/specifications/)              |

### Photo fields and validation rules

| Field                           | Valid partition                                              | Invalid partition                                                             | Boundary values                                                                       |
| ------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `AlbumId`                       | Eksisterende `Albums.Id`                                     | Ikke-eksisterende album,`Guid.Empty`                                          | Eksisterende `AlbumId`, `Guid.Empty`                                                  |
| `Files`                         | Én eller flere JPEG-filer                                    | `null`, tom liste, tom fil, ikke-understøttet format, ugyldig JPEG-signatur   | 1 fil, max antal filer, max antal filer + 1                                           |
| `FileName`                      | Filnavn med `.jpg` eller `.jpeg`                             | Filnavn uden extension, `.png`, `.gif`, `.webp`, ugyldige/særlige tegn        | `a.jpg`, `photo.jpeg`, filnavn med 255 tegn inkl. extension, 256 tegn inkl. extension |
| `AllowedCharacters on FileName` | Kun tilladte tegn i filnavnet                                | Ugyldige eller særlige tegn, eksempelvis `<`, `>`, `?`, `*`, `/`, `\`, `:`    | `photo-01.jpg`, `customer_photo.jpg`, `photo<script>.jpg`                             |
| `FileSize`                      | Filstørrelse inden for tilladt grænse                        | 0 bytes, større end maks. tilladt størrelse                                   | 0 bytes, 1 byte, 50 MB, 50 MB + 1 byte                                                |
| `TotalUploadSize`               | Samlet uploadstørrelse på maks. 250 MB uanset antal billeder | Samlet uploadstørrelse over 250 MB                                            | 0 MB , 1 MB, 250 MB + 1 byte                                                          |
| `ContentType`                   | `image/jpeg`                                                 | `image/png`, `application/pdf`, tom/null content type                         | `image/jpeg`, tom tekst                                                               |
| `JpegSignature`                 | Gyldig JPEG-signatur `0xFF, 0xD8, 0xFF`                      | Filen har `.jpg` eller `.jpeg`, men forkert signatur `0x00, 0x01, 0x02, 0x03` | Gyldig JPEG-header, ugyldig byte-header                                               |
| `BlobName` / `Link`             | Gyldig blob-sti genereret af systemet                        | Tom/null efter upload, manuelt indsendt link fra klient                       | `albums/{albumId}/photos/{photoId}.jpg`, tom tekst                                    |

## dbo.Albums

| Field       | Valid partition                                                            | Invalid partition                                                                | Boundary values                                            |
| ----------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `BookingId` | Eksisterende `Bookings.Id`                                                 | Ikke-eksisterende booking, `null`, `Guid.Empty`                                  | Eksisterende `BookingId`, random GUID, `Guid.Empty`        |
| `Name`      | `1-50` tegn efter `Trim()`: bogstaver, tal, mellemrum og `- _ ' & ( ) . ,` | `null`, tom/kun mellemrum, `>50` tegn eller tegn uden for den tilladte allowlist | `0`, `1`, `50`, `51` tegn                                  |
| `CreatedOn` | Systemgenereret angiver gyldig dato og tid ved oprettelse                  | `null`, ugyldigt datoformat                                                      | tidspunkt ved oprettelse (`now`), Tidspunkt før oprettelse |
| `UpdatedOn` | Samme som `CreatedOn` ved oprettelse eller senere ved opdatering           | Tidligere end `CreatedOn`                                                        | `CreatedOn`, `CreatedOn + 1 min`, `CreatedOn - 1 min`      |

- [Naming Files, Paths, and Namespaces](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)
  - Valid partition tegn med eksampler:

    ```json
        Bryllup - Anna & Peter
        Sommerferie 2026
        Mors 50-års fødselsdag
        Familietur (København)
        New Year's Eve
    ```

  - Tegn der ikke er tilladt (**Invalid**) i filnavne med eksampler:

    ```json
        ikke tilladt tegn: < > / \ | * ? : " ` { } [ ]
        Sommerferie/2026
        Album?
        <script>alert('test')</script> en type af XSS-angreb
    ```

---

## dbo.EventTypes

| Field  | Valid partition                                          | Invalid partition                                                       | Boundary values                            |
| ------ | -------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------ |
| `Id`   | Gyldig unik GUID                                         | `null`, `Guid.Empty`, duplicate ID                                      | Ny GUID, duplicate GUID, `Guid.Empty`      |
| `Name` | Gyldigt eventnavn, fx `Wedding`, `Birthday`, `Corporate` | `null`, tom tekst, over 255 tegn, duplicate hvis navnet skal være unikt | `0` tegn, `1` tegn, `255` tegn, `256` tegn |

---

## dbo.PhotoPackages

| Field         | Valid partition                                   | Invalid partition                                  | Boundary values                                       |
| ------------- | ------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| `Id`          | Gyldig unik GUID                                  | `null`, `Guid.Empty`, duplicate ID                 | Ny GUID, duplicate GUID, `Guid.Empty`                 |
| `EventTypeId` | Eksisterende `EventTypes.Id`                      | Ikke-eksisterende event type, `null`, `Guid.Empty` | Eksisterende event type ID, random GUID, `Guid.Empty` |
| `Name`        | Gyldigt package-navn                              | `null`, tom tekst, over 255 tegn                   | `0` tegn, `1` tegn, `255` tegn, `256` tegn            |
| `PhotoPrice`  | `null`, `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler          | `null`, `-0,01`, `0,00`, `0,01`, `999999,99`          |
| `HourlyPrice` | `null`, `0,00` eller positiv pris med 2 decimaler | Negativ pris, tekst, mere end 2 decimaler          | `null`, `-0,01`, `0,00`, `0,01`, `999999,99`          |
| `PhotoCount`  | `0` eller positivt antal billeder                 | Negativ værdi                                      | `-1`, `0`, `1`, max allowed count                     |

---

## Foreign Key Relations

| Relation                                     | Valid partition                                    | Invalid partition                                       | Boundary values                                          |
| -------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------- |
| `Orders.BookingId -> Bookings.Id`            | Order oprettes med eksisterende booking            | Order oprettes med ikke-eksisterende booking            | Eksisterende `BookingId`, random GUID, `Guid.Empty`      |
| `Payments.OrderId -> Orders.Id`              | Payment oprettes med eksisterende order            | Payment oprettes med ikke-eksisterende order            | Eksisterende `OrderId`, random GUID, `Guid.Empty`        |
| `Albums.OrderId -> Orders.Id`                | Album oprettes med eksisterende order              | Album oprettes med ikke-eksisterende order              | Eksisterende `OrderId`, random GUID, `Guid.Empty`        |
| `Photos.AlbumId -> Albums.Id`                | Photo oprettes med eksisterende album              | Photo oprettes med ikke-eksisterende album              | Eksisterende `AlbumId`, random GUID, `Guid.Empty`        |
| `Orders.PhotoPackageId -> PhotoPackages.Id`  | Order oprettes med eksisterende photo package      | Order oprettes med ikke-eksisterende photo package      | Eksisterende `PhotoPackageId`, random GUID, `Guid.Empty` |
| `PhotoPackages.EventTypeId -> EventTypes.Id` | Photo package oprettes med eksisterende event type | Photo package oprettes med ikke-eksisterende event type | Eksisterende `EventTypeId`, random GUID, `Guid.Empty`    |
| `Bookings.nodeId -> cmsMember.nodeId`        | Booking oprettes med eksisterende member           | Booking oprettes med ikke-eksisterende member           | Eksisterende `nodeId`, `0`, `-1`                         |

---

## Cascade og Delete Tests

| Test case             | Valid partition                                                    | Invalid partition                                                       | Boundary values                                              |
| --------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------ |
| Delete `Booking`      | Booking kan slettes hvis cascade/regler tillader det               | Booking slettes selvom der findes afhængige orders uden korrekt cascade | Booking uden orders, booking med orders                      |
| Delete `Order`        | Order kan slettes hvis afhængige payments/albums håndteres korrekt | Order slettes uden at håndtere payments/albums                          | Order uden payment, order med payment, order med album       |
| Delete `Album`        | Album kan slettes hvis photos håndteres korrekt                    | Album slettes uden at håndtere photos                                   | Album uden photos, album med 1 photo, album med mange photos |
| Delete `EventType`    | EventType kan slettes hvis ingen photo packages bruger den         | EventType slettes selvom den bruges af photo packages                   | EventType uden packages, EventType med packages              |
| Delete `PhotoPackage` | PhotoPackage kan slettes hvis ingen orders bruger den              | PhotoPackage slettes selvom den bruges af orders                        | Package uden orders, package med orders                      |
