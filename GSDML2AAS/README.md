 
# GSDML2AAS
 
**GSDML2AAS** converts the PROFINET device description (GSDML) of a device into an Asset Administration Shell (AAS) and saves it as an AASX package. It also shows the device as a product catalogue page.
 
The tool is a single HTML page. It runs entirely in the browser: no files are uploaded to a server. It is the PROFINET counterpart of [IODD2AAS](../IODD2AAS/).
 
- Input: GSDML V2.x as XML file, as the manufacturer's ZIP package or as GSDX container
- Output: AASX package with AAS metamodel V3.0 (XML serialization)
- License: GPL-3.0-or-later
- Developed at ARENA2036 e.V., Stuttgart, contact: markus.rentschler@arena2036.de
 
---
 
## Contents
 
1. [Features](#features)
2. [Using the app](#using-the-app)
3. [Mapping from GSDML to AAS](#mapping-from-gsdml-to-aas)
4. [Structure of the AASX package](#structure-of-the-aasx-package)
5. [Technical notes](#technical-notes)
6. [Known limitations](#known-limitations)
7. [Legal notes and license](#legal-notes-and-license)
 
---
 
## Features
 
| Area | What the app does |
|---|---|
| **Loading** | Open or drag and drop a GSDML as XML, ZIP or GSDX. From a package, the GSDML XML and the device bitmaps are read automatically. If a package holds several GSDML files, the newest by file name is loaded. The XML encoding declared in the file (e.g. ISO-8859-1) is respected. |
| **Catalogue view** | Device picture, vendor, product family, DAP name and key facts: order number, firmware, PNIO version, conformance and netload class, RT/IRT, minimum update time, ports and media, media redundancy, number of usable modules, Vendor ID / Device ID. |
| **Device access points and languages** | Choose between the device access points (DAPs) of a GSDML, e.g. interface modules with different firmware. Switch between all text languages contained in the GSDML. |
| **Device details** | Identification and communication data, interface and ports (RT classes, send clocks, reduction ratios, MRP, synchronisation, MAU types), filterable module catalogue with slots, order numbers, ident numbers, I/O lengths, I/O data items and parameter records with value texts, channel diagnosis texts. |
| **AAS export** | Digital Nameplate 3.0, Technical Data 1.2 (optionally with the module catalogue) and Handover Documentation 1.2, each optional. Asset kind *Type* or *Instance*. |
| **Product catalogue link** | URL of the device's page in an online product catalogue. Written to `URIOfTheProduct` and shown as a clickable link in the app. |
| **Additional documents** | Attach manuals, data sheets, certificates, CAD files, drawings and other files as further handover documents, each with a VDI 2770 class. |
| **Traceability** | Every value taken from the GSDML carries a qualifier `GSDML:Source` naming where in the GSDML it came from. |
| **Preview** | Tree view of the AAS to be generated, plus the raw `data.xml`, which can be copied. |
| **About** | Built-in instructions, legal disclaimer and license notice. |
 
---
 
## Using the app
 
### 1. Load a GSDML
 
- **From a file:** click **Open GSDML file…** or drop a file anywhere on the page. The ZIP package is better than the bare XML because it also contains the device bitmap. With a bare XML, the BMP files can be selected together with it.
- **Where to get a GSDML:** the button explains where manufacturers publish GSDML files. There is no central GSDML database comparable to IODDfinder.
 
At startup, a fictional sample GSDML ("DemoStation" by "Sample Automation", Vendor ID 0xF000) is loaded so that the app can be tried right away. It has two DAPs, five modules, parameters with value texts, diagnosis texts and English and German texts.
 
### 2. Check the device
 
- The top of the page shows picture, vendor, DAP name and key facts.
- If the GSDML describes several device access points, choose one with the buttons below the facts. The AAS is built for the selected DAP.
- **Language** switches between the text languages contained in the GSDML.
- Below that, the app lists identification and communication data, interface and ports, the modules usable with the selected DAP and the diagnosis texts.
 
### 3. Set up the AAS
 
| Field | Meaning |
|---|---|
| **ID base** | IRI prefix for the ids of AAS, asset and submodels. Replace the default `https://example.com/aas` with your own namespace. |
| **Manufacturer name** | Pre-filled from `DeviceIdentity/VendorName`. Enter the legal company name if the GSDML holds only a short name. |
| **Asset kind** | *Type* describes the device type. *Instance* describes one specific device and additionally asks for serial number, hardware version and firmware version (from the device's I&M0 record; hardware and firmware are pre-filled from the DAP). |
| **Online product catalogue URL** | Full web address (`https://…`) of the device in the manufacturer's online catalogue. Written to `URIOfTheProduct`. If left empty, the asset id is used. |
| **Address** | Street, postcode, city and country code for the Nameplate contact information (optional). |
| **Submodels and files** | Choose Nameplate, Technical Data, module catalogue and the GSDML as handover document. Optionally attach the original package and the device picture. |
| **Additional documents** | Add files with **Add files…** or by dropping them on the box. For each document, title, VDI 2770 class, language, version, document number and status date can be edited. The class and language are guessed from the file name, as in IODD2AAS. |
 
### 4. Save
 
- The tree on the right shows what the AAS will contain. **Show data.xml** displays the raw AAS XML.
- **Save as AASX** creates the package.
- Inside claude.ai, the save dialog only accepts known file types. The file may then arrive as `….aasx.zip`. Remove the `.zip` ending to open it in an AAS tool such as AASX Package Explorer.
 
---
 
## Mapping from GSDML to AAS
 
### Asset information
 
| AAS element | Source |
|---|---|
| `assetKind` | Type or Instance, as selected |
| `globalAssetId` | `<ID base>/<vendor>/<DAP name>/asset[/<serial number>]` |
| `specificAssetIds` | `ManufacturerPartId` (DAP order number), `PROFINETVendorID`, `PROFINETDeviceID`, and for instances `SerialNumber` |
| `defaultThumbnail` | Device picture (`GraphicItemRef Type="DeviceSymbol"` of the DAP), converted from BMP to PNG |
 
### Digital Nameplate (IDTA 02006, version 3.0)
 
| Nameplate element | GSDML source |
|---|---|
| URIOfTheProduct | Online product catalogue URL (entered by the user), otherwise the asset id |
| ManufacturerName | Manufacturer name field (pre-filled from `DeviceIdentity/VendorName/@Value`) |
| ManufacturerProductDesignation | `DeviceAccessPointItem/ModuleInfo/InfoText` (fallback: `DeviceIdentity/InfoText`) |
| ContactInformation › Company, address | Manufacturer name and address fields |
| ManufacturerProductFamily | `DeviceFunction/Family/@ProductFamily` |
| ManufacturerProductType | `DeviceAccessPointItem/ModuleInfo/Name` |
| OrderCodeOfManufacturer, ProductArticleNumberOfManufacturer | `DeviceAccessPointItem/ModuleInfo/OrderNumber` |
| HardwareVersion, FirmwareVersion | Type: `ModuleInfo/HardwareRelease` and `SoftwareRelease` of the DAP. Instance: entered by the user (I&M0). |
| SerialNumber | Instance only: entered by the user (I&M0) |
 
### Technical Data (IDTA 02003, version 1.2)
 
| Section | Content from the GSDML |
|---|---|
| GeneralInformation | Manufacturer name, device picture, order code, part number, product designation |
| ProductClassifications | Left empty: a GSDML contains no ECLASS or IEC CDD class |
| TechnicalProperties › PROFINETCommunication | Vendor ID, Device ID, DAP ident number, PNIO version, GSDML version, conformance / netload / application class, RT classes, IRT, minimum device interval (µs), send clocks (µs), reduction ratios, startup mode, MRP role, synchronisation role, protocols, number of ports, max. input/output length, physical slots, DNS compatible name, shared device, LLDP NoD, system redundancy, PROFIsafe, PROFIenergy, isochronous mode |
| TechnicalProperties › PortNN | One collection per port with name, subslot number, MAU types |
| TechnicalProperties › Modules (optional) | One collection per module usable with the DAP: name, description, order number, module ident number, allowed slots, category, input and output length in bytes, hardware and software release |
| TechnicalProperties › DeviceDescription | Reference to the GSDML document in the Handover Documentation |
| FurtherInformation | Note on the source of the data, and the date from the GSDML file name as `ValidDate` |
 
Electrical and mechanical data such as supply voltage, current consumption, housing or ambient temperature are not part of a GSDML and must be added from the data sheet.
 
### Handover Documentation (IDTA 02004, version 1.2)
 
**The GSDML as document (Document01)**
 
- DocumentId: domain "PROFINET GSDML", value = GSDML file name
- Classifications: VDI 2770 `02-01` (technical specification), VDI 2770 `03-01` (commissioning) and an own classification with system "PROFINET", class "GSDML", so that tools can find the GSDML automatically
- DocumentVersion: all languages of the GSDML, date stamp from the file name as version, title, summary (listing all DAPs), keywords, status date
- DigitalFile01: the GSDML XML, byte-identical to the original (`application/xml`)
- DigitalFile02 (optional): the original package (`application/zip`)
- PreviewFile: the device picture
 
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
aasx/files/<GSDML>.xml            the GSDML
aasx/files/<package>.zip          optional: original GSDML package
aasx/files/<picture>.png          optional: device picture (converted from BMP)
aasx/files/docs/<file>            additional documents
```
 
---
 
## Technical notes
 
- **Single HTML file** without a build step. The only library is [JSZip](https://stuk.github.io/jszip/) 3.10.1 (from cdnjs) for reading the GSDML package and writing the AASX.
- **GSDML parsing** with the browser's `DOMParser`, independent of namespace prefix. Texts are resolved via `ExternalTextList` (primary language English plus all `Language` elements). Modules are resolved via `UseableModules`, submodules via `VirtualSubmoduleList` and `UseableSubmodules`/`SubmoduleList`, parameter values via `ValueList`.
- **I/O lengths** are summed from the `DataItem` elements of all submodules, using the PROFINET data type sizes or the `Length` attribute.
- **Time values:** `MinDeviceInterval` and `SendClock` are given in units of 31.25 µs and converted to µs.
- **Pictures:** GSDML bitmaps (BMP) are converted to PNG in the browser.
- **Validation:** generated packages were checked with the [aas-core3.0](https://github.com/aas-core-works/aas-core3.0-python) library (de-serialization and verification of all metamodel constraints), with no errors. Tested with the built-in sample and with the GSDML of the RT-Labs p-net sample application (ISO-8859-1, ZIP with BMP).
- **Privacy:** all processing happens locally in the browser. Only the font (Google Fonts) and JSZip (cdnjs) are loaded from public servers.
 
---
 
## Known limitations
 
- **Placeholder semantic IDs:** PROFINET specific properties use the namespace `https://example.com/semantics/profinet/1/0/`, because no standardized mapping (e.g. ECLASS) is available yet.
- **ECLASS IRDIs and IDTA template IDs** were entered from the templates' known values. Before productive use, check them against the official IDTA submodel templates.
- **URIOfTheProduct** is intended in the Nameplate for the IEC 61406 identification link. The app writes the online catalogue URL there.
- **No product class:** a GSDML contains no ECLASS class. `ProductClassifications` stays empty.
- **Parameters and I/O data items** are shown in the app but not copied into the AAS. They remain in the attached GSDML, so that there is no second source that can drift from it.
- **One DAP per AAS:** the AAS describes the selected device access point. For a GSDML with several DAPs, create one AASX per DAP.
- **GSDX:** the container is read like a ZIP; its signature is not checked.
- **Engineering:** the AAS does not replace the GSDML for configuring a PROFINET controller.
- **File extension:** inside claude.ai the package may be saved as `.aasx.zip`.
 
---
 
## Legal notes and license
 
### Disclaimer
 
GSDML2AAS is provided "as is", without warranty of any kind. The generated AAS may be incomplete or contain errors and must be checked before use in engineering, operation, procurement or any safety-related context. The generated files do not replace the manufacturer's official documentation.
 
GSDML files, device pictures and documents belong to their manufacturers and remain subject to their terms. The built-in sample is a fictional device and describes no real product. PROFINET is a registered trademark of PROFIBUS Nutzerorganisation e.V. (PNO). GSDML is specified by PROFIBUS & PROFINET International (PI). AAS submodel templates are published by the Industrial Digital Twin Association (IDTA). GSDML2AAS is an independent tool and is not affiliated with these organisations or with device manufacturers.
 
### License
 
```
GSDML2AAS – GSDML to Asset Administration Shell converter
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
 
AASX files created with GSDML2AAS are not covered by the GPL. Third-party content contained in them keeps its own terms.
 
### Third-party components
 
| Component | License |
|---|---|
| JSZip 3.10.1, © Stuart Knightley and contributors | MIT or GPLv3 (used under GPLv3) |
| Hanken Grotesk typeface | SIL Open Font License 1.1 |
| ARENA2036 logo, © ARENA2036 e.V. | Not covered by the GPL. Redistributing a changed version with the logo may require ARENA2036 e.V.'s permission. |
 
