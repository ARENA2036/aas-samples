
# IODD2AAS
 
**IODD2AAS** converts the IO-Link Device Description (IODD) of a device into an Asset Administration Shell (AAS) and saves it as an AASX package. It also shows the device as a product catalogue page.
 
The tool is a single HTML page. It runs entirely in the browser: no files are uploaded to a server.
 
- Input: IODD 1.0.1 or IODD 1.1, as XML file or as IODD ZIP package (e.g. from [IODDfinder](https://ioddfinder.io-link.com/))
- Output: AASX package with AAS metamodel V3.0 (XML serialization)
- License: GPL-3.0-or-later
- Developed at ARENA2036 e.V., Stuttgart, contact: markus.rentschler@arena2036.de

<img width="430" height="1235" alt="image" src="https://github.com/user-attachments/assets/c2698969-9b49-40db-abd3-23abf6f02dfc" />
 
---
 
## Contents
 
1. [Features](#features)
2. [Using the app](#using-the-app)
3. [Mapping from IODD to AAS](#mapping-from-iodd-to-aas)
4. [Structure of the AASX package](#structure-of-the-aasx-package)
5. [Technical notes](#technical-notes)
6. [Known limitations](#known-limitations)
7. [Legal notes and license](#legal-notes-and-license)
 
---
 
## Features
 
| Area | What the app does |
|---|---|
| **Loading** | Open or drag and drop an IODD as XML or ZIP. From a ZIP, the IODD XML, device picture and vendor logo are read automatically. |
| **IODDfinder** | Step-by-step guide for downloading an IODD from IODDfinder and loading it into the app. |
| **Catalogue view** | Device picture, vendor logo, product name, description and key facts: order number, IO-Link revision, transmission rate, minimum cycle time, process data length, Vendor ID / Device ID, SIO mode. |
| **Variants and languages** | Choose between device variants when one IODD covers several devices. Switch between all text languages contained in the IODD. |
| **Device details** | Identification and communication data, process data with bit layout and record items, filterable parameter table, events. |
| **AAS export** | Digital Nameplate 3.0, Technical Data 1.2 and Handover Documentation 1.2, each optional. Asset kind *Type* or *Instance*. |
| **Product catalogue link** | URL of the device's page in an online product catalogue. Written to `URIOfTheProduct` and shown as a clickable link in the app. |
| **Additional documents** | Attach manuals, data sheets, certificates, CAD files, drawings and other files as further handover documents, each with a VDI 2770 class. |
| **Traceability** | Every value taken from the IODD carries a qualifier `IODD:Source` naming where in the IODD it came from. |
| **Preview** | Tree view of the AAS to be generated, plus the raw `data.xml`, which can be copied. |
| **About** | Built-in instructions, legal disclaimer and license notice. |
 
---
 
## Using the app
 
### 1. Load an IODD
 
- **From a file:** click **Open IODD file…** or drop a file anywhere on the page. The IODD ZIP package is better than the bare XML because it also contains the device picture and vendor logo.
- **From IODDfinder:** click **From IODDfinder** and follow the three steps: search for the device on ioddfinder.io-link.com, click **Download** on its page, and drop the downloaded ZIP into the app.
 
At startup, a sample IODD (Balluff BOD 24K LI04-S92) is loaded so that the app can be tried right away.
 
### 2. Check the device
 
- The top of the page shows picture, vendor, product name and key facts.
- If the IODD describes several devices, choose the variant with the buttons below the facts.
- **Language** switches between the text languages contained in the IODD.
- Below that, the app lists identification and communication data, process data, parameters and events.
 
### 3. Set up the AAS
 
| Field | Meaning |
|---|---|
| **ID base** | IRI prefix for the ids of AAS, asset and submodels. Replace the default `https://example.com/aas` with your own namespace. |
| **Manufacturer name** | Pre-filled from the IODD. The IODD often contains only a short name, so enter the legal company name. |
| **Asset kind** | *Type* describes the device type. *Instance* describes one specific device and additionally asks for serial number, hardware version and firmware version (ISDU indexes 21–23). |
| **Online product catalogue URL** | Full web address (`https://…`) of the device in the manufacturer's online catalogue. Written to `URIOfTheProduct`. If left empty, the asset id is used. |
| **Address** | Street, postcode, city and country code for the Nameplate contact information (optional). |
| **Submodels and files** | Choose Nameplate, Technical Data and the IODD as handover document. Optionally attach the original IODD ZIP, the device picture and the vendor logo. |
| **Additional documents** | Add files with **Add files…** or by dropping them on the box. For each document, title, VDI 2770 class, language, version, document number and status date can be edited. |
 
When documents are added, the app suggests a VDI 2770 class and a language based on the file name and type:
 
| File name contains / file type | Suggested class |
|---|---|
| STEP, IGES, STL, DXF, DWG and other CAD formats; "drawing", "Zeichnung", "Maßbild" | 02-02 Drawings, plans |
| "certificate", "Zertifikat", "declaration", "Konformität", "CE", "ATEX", "RoHS" | 02-04 Certificates, declarations |
| "data sheet", "Datenblatt" | 02-01 Technical specification |
| "mounting", "installation", "commissioning", "Inbetriebnahme" | 03-01 Commissioning, de-commissioning |
| "safety", "Sicherheit" | 03-03 General safety |
| "maintenance", "Wartung" | 03-04 Inspection, maintenance, testing |
| "spare parts", "Ersatzteile" | 03-06 Spare parts |
| "manual", "Handbuch", "Anleitung", "operating" | 03-02 Operation |
| anything else | 02-01 Technical specification |
 
### 4. Save
 
- The tree on the right shows what the AAS will contain. **Show data.xml** displays the raw AAS XML.
- **Save as AASX** creates the package.
- Inside claude.ai, the save dialog only accepts known file types. The file may then arrive as `….aasx.zip`. Remove the `.zip` ending to open it in an AAS tool such as AASX Package Explorer.
 
---
 
## Mapping from IODD to AAS
 
### Asset information
 
| AAS element | Source |
|---|---|
| `assetKind` | Type or Instance, as selected |
| `globalAssetId` | `<ID base>/<vendor>/<product>/asset[/<serial number>]` |
| `specificAssetIds` | `ManufacturerPartId` (product ID), `IOLinkVendorID`, `IOLinkDeviceID`, and for instances `SerialNumber` |
| `defaultThumbnail` | Device picture (`deviceSymbol`) |
 
### Digital Nameplate (IDTA 02006, version 3.0)
 
| Nameplate element | IODD source |
|---|---|
| URIOfTheProduct | Online product catalogue URL (entered by the user), otherwise the asset id |
| ManufacturerName | Manufacturer name field (pre-filled from `vendorName`, `VendorText` or `V_VendorName`) |
| ManufacturerProductDesignation | `DeviceVariant/ProductText` (IODD 1.0.1) or `Description` (IODD 1.1) |
| ContactInformation › Company, address | Manufacturer name and address fields |
| ContactInformation › AddressOfAdditionalLink | `DeviceIdentity/VendorUrl` |
| ManufacturerProductFamily | `DeviceIdentity/DeviceFamily` |
| ManufacturerProductType | `DeviceVariant/ProductName` (IODD 1.0.1) or `Name` (IODD 1.1) |
| OrderCodeOfManufacturer, ProductArticleNumberOfManufacturer | `DeviceVariant/@productId` |
| SerialNumber, HardwareVersion, FirmwareVersion | Instance only: entered by the user. The IODD declares them as standard variables (ISDU indexes 21, 22, 23); the values are read from the device. |
 
If the variant name is missing, the app falls back to `DeviceName`, then the `V_ProductName` default value, then the product ID.
 
### Technical Data (IDTA 02003, version 1.2)
 
| Section | Content from the IODD |
|---|---|
| GeneralInformation | Manufacturer name, vendor logo, device picture, order code, part number, product designation |
| ProductClassifications | Left empty: an IODD contains no ECLASS or IEC CDD class |
| TechnicalProperties › IOLinkCommunication | Vendor ID, Device ID, IO-Link revision, transmission rate (COM1/2/3 and bit/s), minimum cycle time, SIO mode, physical layer, M-sequence capability, process data in/out length, connection type, data storage, block parameter, profile characteristic |
| TechnicalProperties › ProcessDataNN | One collection per process data layout, with condition, data type, bit length, value range, single values and record items |
| TechnicalProperties › DeviceDescription | Reference to the IODD document in the Handover Documentation |
| FurtherInformation | Note on the source of the data, and the IODD release date as `ValidDate` |
 
Optical, electrical and mechanical data such as measuring range, supply voltage or housing are not part of an IODD and must be added from the data sheet.
 
### Handover Documentation (IDTA 02004, version 1.2)
 
**The IODD as document (Document01)**
 
- DocumentId: domain "IO-Link IODD", value = IODD file name
- Classifications: VDI 2770 `02-01` (technical specification), VDI 2770 `03-01` (commissioning) and an own classification with system "IO-Link", class "IODD", so that tools can find the IODD automatically
- DocumentVersion: all languages of the IODD, version and release date from `DocumentInfo`, title, summary, keywords
- DigitalFile01: the IODD XML (`application/xml`)
- DigitalFile02 (optional): the original IODD ZIP (`application/zip`)
- PreviewFile: the device picture
 
**Additional documents (Document02 …)**
 
- DocumentId: domain = manufacturer name, value = document number or file name
- Classification: the chosen VDI 2770 class
- DocumentVersion: language, version, title, summary, keywords, status date, organisation
- DigitalFile01: the uploaded file with a MIME type derived from its extension (e.g. `application/pdf`, `model/step`)
 
---
 
## Structure of the AASX package
 
```
[Content_Types].xml
_rels/.rels                       → aasx-origin, thumbnail
aasx/aasx-origin
aasx/_rels/aasx-origin.rels       → aas-spec: /aasx/data.xml
aasx/data.xml                     AAS environment (V3.0 XML)
aasx/_rels/data.xml.rels          → aas-suppl: all supplementary files
aasx/files/<IODD>.xml             the IODD
aasx/files/<IODD>.zip             optional: original IODD package
aasx/files/<picture>, <logo>      optional: device picture, vendor logo
aasx/files/docs/<file>            additional documents
```
 
The package follows the AASX conventions of the AAS specification (Part 5). File names are kept as they are and only cleaned of special characters. Files with the same name are numbered automatically.
 
---
 
## Technical notes
 
- **Single HTML file** without a build step. The only library is [JSZip](https://stuk.github.io/jszip/) 3.10.1 (from cdnjs) for reading the IODD ZIP and writing the AASX.
- **IODD parsing** with the browser's `DOMParser`, independent of namespace prefix. Both IODD schemas are supported: `http://www.io-link.com/IODD/2009/11` (IODD 1.0.1) and `http://www.io-link.com/IODD/2010/10` (IODD 1.1).
- **Data types** are resolved from inline `Datatype`, `SimpleDatatype` and `DatatypeRef` via the `DatatypeCollection`, including value ranges, single values and record items.
- **Validation:** generated packages were checked with the [aas-core3.0](https://github.com/aas-core-works/aas-core3.0-python) library (de-serialization and verification of all metamodel constraints), with no errors.
- **Privacy:** all processing happens locally in the browser. Only the font (Google Fonts) and JSZip (cdnjs) are loaded from public servers.
- **Hosting in claude.ai:** the artifact runs in a sandbox that blocks requests to other servers. A direct search on IODDfinder is therefore not possible from the app; the IODDfinder API also sends no CORS headers.
 
---
 
## Known limitations
 
- **Placeholder semantic IDs:** IO-Link specific properties use the namespace `https://example.com/semantics/iolink/1/0/`, because no standardized mapping (e.g. ECLASS) is available yet.
- **ECLASS IRDIs and IDTA template IDs** were entered from the templates' known values. Before productive use, check them against the official IDTA submodel templates.
- **URIOfTheProduct** is intended in the Nameplate for the IEC 61406 identification link. The app writes the online catalogue URL there. If both are needed, the catalogue URL should go into a separate property.
- **No product class:** an IODD contains no ECLASS class. `ProductClassifications` stays empty.
- **Parameters** are not copied into the AAS. They remain in the attached IODD, so that there is no second source that can drift from it.
- **Unit codes** of the IODD (IO-Link unit codes) are not yet converted into units.
- **IODDfinder** cannot be searched directly from the app (see technical notes).
- **File extension:** inside claude.ai the package may be saved as `.aasx.zip`.
 
---
 
## Legal notes and license
 
### Disclaimer
 
IODD2AAS is provided "as is", without warranty of any kind. The generated AAS may be incomplete or contain errors and must be checked before use in engineering, operation, procurement or any safety-related context. The generated files do not replace the manufacturer's official documentation.
 
IODDs, device pictures, logos and documents belong to their manufacturers and remain subject to their terms. IO-Link is a registered trademark of PROFIBUS Nutzerorganisation e.V. (PNO). IODDfinder is a service of the IO-Link Community. AAS submodel templates are published by the Industrial Digital Twin Association (IDTA). IODD2AAS is an independent tool and is not affiliated with these organisations or with device manufacturers.
 
### License
 
```
IODD2AAS – IODD to Asset Administration Shell converter
Copyright (C) 2026 Markus Rentschler, ARENA2036 e.V.
 
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.
 
This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.
 
You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
 
AASX files created with IODD2AAS are not covered by the GPL. Third-party content contained in them keeps its own terms.
 
### Third-party components
 
| Component | License |
|---|---|
| JSZip 3.10.1, © Stuart Knightley and contributors | MIT or GPLv3 (used under GPLv3) |
| Hanken Grotesk typeface | SIL Open Font License 1.1 |
| ARENA2036 logo, © ARENA2036 e.V. | Not covered by the GPL. Redistributing a changed version with the logo may require ARENA2036 e.V.'s permission. |
 
