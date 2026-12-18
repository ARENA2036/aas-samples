# EDS2AAS
 
**EDS2AAS** converts the Electronic Data Sheet (EDS) of an EtherNet/IP device into an Asset Administration Shell (AAS) and saves it as an AASX package. It also shows the device as a product catalogue page.
 
The tool is a single HTML page. It runs entirely in the browser: no files are uploaded to a server. It is the EtherNet/IP counterpart of [IODD2AAS](../IODD2AAS/) and [GSDML2AAS](../GSDML2AAS/).
 
- Input: EDS file (`.eds`) or the manufacturer's ZIP package with one or more EDS files and icons
- Output: AASX package with AAS metamodel V3.0 (XML serialization)
- License: GPL-3.0-or-later
- Developed at ARENA2036 e.V., Stuttgart, contact: markus.rentschler@arena2036.de
 
---
 
## Contents
 
1. [Features](#features)
2. [Using the app](#using-the-app)
3. [Mapping from EDS to AAS](#mapping-from-eds-to-aas)
4. [Structure of the AASX package](#structure-of-the-aasx-package)
5. [Technical notes](#technical-notes)
6. [Known limitations](#known-limitations)
7. [Legal notes and license](#legal-notes-and-license)
 
---
 
## Features
 
| Area | What the app does |
|---|---|
| **Loading** | Open or drag and drop an EDS file or a ZIP package. From a ZIP, all EDS files and icons are read. An EDS can also be selected together with its ICO file. |
| **Several EDS files** | If a package holds several EDS files (several products or firmware revisions), choose one with buttons. The AAS is built for the selected EDS. |
| **Catalogue view** | Device icon, vendor, device type, product name and key facts: catalog number, revision, device type, Ethernet ports, number of I/O connections, RPI range, DLR, Vendor ID / product code. |
| **Device details** | Identification and network (ports, DLR, QoS, LLDP, CIP Safety/Motion markers, connection capacity), I/O connections with application type, transport class, triggers, O→T/T→O sizes, assemblies with member bar, connection types, real-time format, RPI and decoded path, assemblies table, filterable parameter table with groups, enumerations and scaling, declared CIP object classes. |
| **AAS export** | Digital Nameplate 3.0, Technical Data 1.2 (optionally with I/O connections and assemblies) and Handover Documentation 1.2, each optional. Asset kind *Type* or *Instance*. |
| **Product catalogue link** | URL of the device's page in an online product catalogue. Written to `URIOfTheProduct` and shown as a clickable link in the app. |
| **Additional documents** | Attach manuals, data sheets, certificates, CAD files, drawings and other files as further handover documents, each with a VDI 2770 class. |
| **Traceability** | Every value taken from the EDS carries a qualifier `EDS:Source` naming the section and keyword it came from. |
| **Preview** | Tree view of the AAS to be generated, plus the raw `data.xml`, which can be copied. |
| **About** | Built-in instructions, legal disclaimer and license notice. |
 
---
 
## Using the app
 
### 1. Load an EDS
 
- **From a file:** click **Open EDS file…** or drop a file anywhere on the page. Select the ICO file together with a bare EDS to get the device icon, unless the EDS embeds it in `IconContents`.
- **Where to get an EDS:** the button explains where manufacturers publish EDS files.
 
At startup, a fictional sample EDS ("DemoLink EIP 8DI/8DQ" by "Sample Automation") is loaded so that the app can be tried right away. It has two Ethernet ports with DLR, three I/O connections (exclusive owner, input only, listen only), three assemblies and eight parameters in three groups, with enumerations and scaling.
 
### 2. Check the device
 
- The top of the page shows icon, vendor, product name and key facts.
- Below that, the app lists identification and network data, the I/O connections, assemblies, parameters and CIP object classes.
 
### 3. Set up the AAS
 
| Field | Meaning |
|---|---|
| **ID base** | IRI prefix for the ids of AAS, asset and submodels. Replace the default `https://example.com/aas` with your own namespace. |
| **Manufacturer name** | Pre-filled from `[Device] VendName`. Enter the legal company name if needed. |
| **Asset kind** | *Type* describes the device type. *Instance* describes one specific device and additionally asks for serial number (Identity object, attribute 6), hardware version and firmware version (Identity object, attribute 4; pre-filled with MajRev.MinRev). |
| **Online product catalogue URL** | Full web address (`https://…`) of the device in the manufacturer's online catalogue. Written to `URIOfTheProduct`. If left empty, the asset id is used. |
| **Address** | Street, postcode, city and country code for the Nameplate contact information (optional). |
| **Submodels and files** | Choose Nameplate, Technical Data, connections and assemblies, and the EDS as handover document. Optionally attach the original package and the device icon. |
| **Additional documents** | As in IODD2AAS: title, VDI 2770 class, language, version, document number and status date per document; class and language are guessed from the file name. |
 
### 4. Save
 
- The tree on the right shows what the AAS will contain. **Show data.xml** displays the raw AAS XML.
- **Save as AASX** creates the package.
- Inside claude.ai, the save dialog only accepts known file types. The file may then arrive as `….aasx.zip`. Remove the `.zip` ending to open it in an AAS tool such as AASX Package Explorer.
 
---
 
## Mapping from EDS to AAS
 
### Asset information
 
| AAS element | Source |
|---|---|
| `assetKind` | Type or Instance, as selected |
| `globalAssetId` | `<ID base>/<vendor>/<catalog number>/asset[/<serial number>]` |
| `specificAssetIds` | `ManufacturerPartId` (Catalog), `CIPVendorID` (VendCode), `CIPDeviceType` (ProdType), `CIPProductCode` (ProdCode), and for instances `SerialNumber` |
| `defaultThumbnail` | Device icon (`Icon` file or `IconContents`), converted from ICO to PNG |
 
### Digital Nameplate (IDTA 02006, version 3.0)
 
| Nameplate element | EDS source |
|---|---|
| URIOfTheProduct | Online product catalogue URL (entered by the user), otherwise the asset id |
| ManufacturerName | Manufacturer name field (pre-filled from `[Device] VendName`) |
| ManufacturerProductDesignation | `[Device] ProdName` and `ProdTypeStr` |
| ContactInformation › Company, address | Manufacturer name and address fields |
| ContactInformation › AddressOfAdditionalLink | `[File] HomeURL` |
| ManufacturerProductFamily | `[Device] ProdTypeStr` (CIP device type) |
| ManufacturerProductType | `[Device] ProdName` |
| OrderCodeOfManufacturer, ProductArticleNumberOfManufacturer | `[Device] Catalog` |
| FirmwareVersion | Type: `MajRev.MinRev`. Instance: entered by the user. |
| SerialNumber, HardwareVersion | Instance only: entered by the user |
 
### Technical Data (IDTA 02003, version 1.2)
 
| Section | Content from the EDS |
|---|---|
| GeneralInformation | Manufacturer name, device icon, order code, part number, product designation |
| ProductClassifications | Left empty: an EDS contains no ECLASS or IEC CDD class |
| TechnicalProperties › EtherNetIPCommunication | CIP Vendor ID, device type, product code, major and minor revision, networks (`[Device Classification]`), number and labels of Ethernet ports, DLR, QoS and LLDP support, CIP Safety marker, number of I/O connections, min. and max. RPI (µs), all numeric `[Capacity]` entries |
| TechnicalProperties › ConnectionNN (optional) | Per connection: name, help, application type, transport class, triggers, O→T and T→O size, assembly instance and name, connection types, priorities, real-time format, RPI default/min/max (µs), configuration size and assembly, path |
| TechnicalProperties › Assemblies (optional) | Per assembly: name, instance, size |
| TechnicalProperties › DeviceDescription | Reference to the EDS document in the Handover Documentation |
| FurtherInformation | Note on the source of the data, and `[File] ModDate` (or `CreateDate`) as `ValidDate` |
 
### Handover Documentation (IDTA 02004, version 1.2)
 
**The EDS as document (Document01)**
 
- DocumentId: domain "EtherNet/IP EDS", value = EDS file name
- Classifications: VDI 2770 `02-01`, VDI 2770 `03-01` and an own classification with system "CIP", class "EDS"
- DocumentVersion: language `en`, `[File] Revision` as version, title, summary, keywords, `ModDate` as status date
- DigitalFile01: the EDS, byte-identical to the original (`text/plain`)
- DigitalFile02 (optional): the original package (`application/zip`)
- PreviewFile: the device icon
 
**Additional documents (Document02 …)** as in IODD2AAS.
 
---
 
## Structure of the AASX package
 
```
[Content_Types].xml
_rels/.rels                       → aasx-origin, thumbnail
aasx/aasx-origin
aasx/_rels/aasx-origin.rels       → aas-spec: /aasx/data.xml
aasx/data.xml                     AAS environment (V3.0 XML)
aasx/_rels/data.xml.rels          → aas-suppl: all supplementary files
aasx/files/<EDS>.eds              the EDS
aasx/files/<package>.zip          optional: original EDS package
aasx/files/<icon>.png             optional: device icon (converted from ICO)
aasx/files/docs/<file>            additional documents
```
 
---
 
## Technical notes
 
- **Single HTML file** without a build step. The only library is [JSZip](https://stuk.github.io/jszip/) 3.10.1 (from cdnjs).
- **EDS parsing** with a tokenizer for the EDS syntax: `[Section]` headers, `Keyword = field, field, …;` entries over several lines, `$` comments and quoted strings (adjacent strings are joined). Text is read as UTF-8, with Windows-1252 as fallback.
- **Connections** are decoded from the trigger/transport word (bits 0–15 transport classes, 16–18 triggers, 24–27 listen only / input only / exclusive owner / redundant owner, 31 server) and the connection parameters word (fixed/variable sizes, real-time format in bits 8–10 and 12–14, connection types in bits 16–18 and 20–22, priorities in bits 24–26 and 28–30). Empty sizes are taken from the referenced assembly. RPI values come from the referenced parameter (min, max, default in µs). Paths are decoded (class, configuration instance, O→T and T→O connection points).
- **Parameters:** data types are resolved from the CIP type codes (0xC1 BOOL … 0xDE STRINGI), access from descriptor bit 4 (read only), enumerations from `EnumN`, groups from `[Groups]`, and scaling (multiplier, divisor, base, offset, decimal places) is applied to min, max and default values.
- **Icons:** ICO files and embedded `IconContents` (base64) are converted to PNG in the browser.
- **Validation:** generated packages were checked with the [aas-core3.0](https://github.com/aas-core-works/aas-core3.0-python) library (de-serialization and verification of all metamodel constraints), with no errors. Tested with the built-in sample, with the EDS of the OpENer sample application, with a ZIP holding two EDS revisions and an ICO, and with an EDS carrying `IconContents`.
- **Privacy:** all processing happens locally in the browser. Only the font (Google Fonts) and JSZip (cdnjs) are loaded from public servers.
 
---
 
## Known limitations
 
- **Placeholder semantic IDs:** EtherNet/IP and CIP specific properties use the namespace `https://example.com/semantics/ethernetip/1/0/`, because no standardized mapping (e.g. ECLASS) is available yet.
- **ECLASS IRDIs and IDTA template IDs** were entered from the templates' known values. Before productive use, check them against the official IDTA submodel templates.
- **No product class:** an EDS contains no ECLASS class. `ProductClassifications` stays empty.
- **Parameters** are shown in the app but not copied into the AAS. They remain in the attached EDS, so that there is no second source that can drift from it.
- **Modular EDS** (chassis and module EDS files with `[Modular]` sections), CIP Safety and CIP Motion sections are recognised but not mapped in detail.
- **Real-time formats:** the names for the values of the real-time transfer format bits follow common EDS practice (3 = heartbeat, 4 = 32-bit run/idle header); other values are shown as numbers.
- **Languages:** international strings in EDS files are not evaluated; texts are written as English.
- **File extension:** inside claude.ai the package may be saved as `.aasx.zip`.
 
---
 
## Legal notes and license
 
### Disclaimer
 
EDS2AAS is provided "as is", without warranty of any kind. The generated AAS may be incomplete or contain errors and must be checked before use in engineering, operation, procurement or any safety-related context. The generated files do not replace the manufacturer's official documentation.
 
EDS files, device icons and documents belong to their manufacturers and remain subject to their terms. The built-in sample is a fictional device and describes no real product. EtherNet/IP, CIP and DeviceNet are trademarks of ODVA, Inc. AAS submodel templates are published by the Industrial Digital Twin Association (IDTA). EDS2AAS is an independent tool and is not affiliated with these organisations or with device manufacturers.
 
### License
 
```
EDS2AAS – EDS to Asset Administration Shell converter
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
 
AASX files created with EDS2AAS are not covered by the GPL. Third-party content contained in them keeps its own terms.
 
### Third-party components
 
| Component | License |
|---|---|
| JSZip 3.10.1, © Stuart Knightley and contributors | MIT or GPLv3 (used under GPLv3) |
| Hanken Grotesk typeface | SIL Open Font License 1.1 |
| ARENA2036 logo, © ARENA2036 e.V. | Not covered by the GPL. Redistributing a changed version with the logo may require ARENA2036 e.V.'s permission. |
 
