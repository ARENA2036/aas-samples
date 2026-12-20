# AAS-Viewer
 
**AAS-Viewer** displays Asset Administration Shells (AAS) in the browser, either in **product catalogue** style with cards and data sheets or in an **explorer** style with a navigation tree and detail view. Semantic references are clickable and are resolved through the ConceptDescriptions contained in the loaded files.
 
The tool is a single HTML page. It runs entirely in the browser: no files are uploaded to a server.
 
- Input: AASX packages and AAS environments as JSON or XML, metamodel V2 and V3
- Output: none, the app is a viewer only
- User interface language: German
- License: GPL-3.0-or-later
- Version: 1.0.0 (2026-12-20)
- Developed at ARENA2036 e.V., Stuttgart, contact: markus.rentschler@arena2036.de
 
---
 
## Contents
 
1. [Features](#features)
2. [Using the app](#using-the-app)
3. [Supported formats](#supported-formats)
4. [How the catalogue view is filled](#how-the-catalogue-view-is-filled)
5. [Semantic references](#semantic-references)
6. [Technical notes](#technical-notes)
7. [Known limitations](#known-limitations)
8. [Legal notes and license](#legal-notes-and-license)
 
---
 
## Features
 
| Area | What the app does |
|---|---|
| **Loading** | Open or drag and drop AASX, JSON and XML files, or paste JSON/XML text. Several files can be loaded at the same time. |
| **AASX packages** | The package is unpacked in the browser. The app follows the OPC relationships (`aasx-origin`, `aas-spec`) to the AAS file and makes the package thumbnail and supplementary files (pictures, PDFs) available. |
| **Product catalogue** | One card per AAS with picture, manufacturer, product designation, article and serial number. Search and filters for manufacturer and asset kind (Type/Instance). |
| **Data sheet** | Clicking a card opens a product page: key facts, picture gallery, every submodel as a property table with units, and a list of the documents contained. |
| **Explorer** | Navigation tree File › AAS › Submodel › Elements, plus ConceptDescriptions. Element types are marked with short labels (Prop, MLP, Rng, SMC, SML, Ent, Rel, Ref, File …). Keyboard navigation and full-text search. |
| **Detail view** | Path, value, semantics, qualifiers, child elements and the raw data (JSON or XML) of the selected node. For a ConceptDescription, the list of elements that use it. |
| **Semantic references** | Every semantic ID, value ID, unit ID and reference is clickable. A side panel shows name, definition, unit and value list from the matching ConceptDescription and links to the target in the explorer or to an external resolver. |
| **Languages** | Multi-language texts are shown in the selected language (DE, EN, FR, ES, IT, ZH), with fallback to English and then to the first language present. |
| **About** | Built-in instructions, legal disclaimer, license notice and version history. |
 
---
 
## Using the app
 
### 1. Load files
 
- **From a file:** click **Dateien öffnen** (Open files) or drop one or more files anywhere on the page.
- **From the clipboard:** paste JSON or XML text with Ctrl+V while no input field has focus.
- At start, a fictitious sample wire harness (connector, cable and harness instance) is loaded. It is replaced as soon as you load your own file.
- To close a file, select it in the explorer and click **Datei schließen** (Close file).
 
### 2. Product catalogue
 
- Switch to the view with **Produktkatalog** (Product catalogue) in the header.
- Narrow the list with the search field and the filters for manufacturer and asset kind.
- Click a card to open its data sheet. **Im Explorer öffnen** (Open in explorer) jumps to the AAS in the explorer; **im Explorer** next to each submodel jumps to that submodel.
 
### 3. Explorer
 
- Switch to the view with **Explorer** in the header.
- Click a node to show its details. With the keyboard, Arrow Up/Down selects, Arrow Right/Left expands and collapses. **+** and **−** expand or collapse the whole tree.
- The search field finds elements by idShort, value, display name and semantic ID. Clicking a hit selects the element in the tree.
- Names in tables and breadcrumbs are links to the corresponding node.
 
### 4. Semantic references
 
- Click a semantic ID chip anywhere in the app to open the side panel (see [Semantic references](#semantic-references)).
- Under **Einstellungen** (Settings), set where **Extern öffnen** (Open externally) leads for ECLASS IRDIs, IEC CDD IRDIs and other identifiers.
 
---
 
## Supported formats
 
| Format | Versions | Notes |
|---|---|---|
| AASX (`.aasx`) | V2 and V3 | Relationship types of both namespaces (`admin-shell.io` and `www.admin-shell.io`). If no `aas-spec` relationship exists, the first JSON or XML file in the package is used. ZIP64 is supported. |
| JSON (`.json`) | V2 and V3 | Complete environments (`assetAdministrationShells`, `submodels`, `conceptDescriptions`), single objects (`Submodel`, `AssetAdministrationShell`, `ConceptDescription`) and paged API responses with a `result` array. |
| XML (`.xml`) | V2 and V3 | Recognized by namespace, independent of prefix. V2 wrapper elements (`submodelElement`, `submodelRef`, `langString` with `lang` attribute, IEC 61360 namespace) are handled. |
 
All submodel element types are shown: Property, MultiLanguageProperty, Range, File, Blob, ReferenceElement, RelationshipElement, AnnotatedRelationshipElement, SubmodelElementCollection, SubmodelElementList, Entity, Operation (input, output and in-output variables), Capability and BasicEventElement (V2: BasicEvent).
 
In V2 files, the asset referenced by `assetRef` is mapped to the global asset ID and asset kind of the AAS.
 
---
 
## How the catalogue view is filled
 
The catalogue looks for elements by the idShorts of the IDTA submodel templates. The Digital Nameplate is searched first, then Technical Data, then all other submodels.
 
| Catalogue field | idShorts searched |
|---|---|
| Product name | `ManufacturerProductDesignation`, otherwise display name or idShort of the AAS |
| Manufacturer | `ManufacturerName` |
| Product family / type | `ManufacturerProductFamily`, `ManufacturerProductRoot`, `ManufacturerProductType` |
| Article number | `ProductArticleNumberOfManufacturer`, `ManufacturerArticleNumber`, `ManufacturerPartNumber` |
| Order code | `OrderCodeOfManufacturer`, `ManufacturerOrderCode` |
| Serial number, year | `SerialNumber`, `YearOfConstruction`, `DateOfManufacture` |
| Versions, origin | `HardwareVersion`, `FirmwareVersion`, `SoftwareVersion`, `CountryOfOrigin` |
 
Submodels are recognized as Nameplate or Technical Data by idShort or semantic ID.
 
**Picture**, in this order: `defaultThumbnail` of the AAS, File elements whose idShort contains *image*, *picture* or *photo* (not *logo*), the package thumbnail, any other image file.
 
**Property labels** in the data sheet: display name of the element, otherwise the preferred name of its ConceptDescription, otherwise the idShort. **Units** come from the IEC 61360 data specification of the element or of its ConceptDescription.
 
---
 
## Semantic references
 
The side panel for a semantic ID shows:
 
- the identifier, its kind (ECLASS IRDI, IEC CDD IRDI, IDTA/admin-shell.io, URL, URN, other) and the reference type;
- all keys, if the reference has more than one;
- preferred name, short name, definition, unit, unit ID, data type, symbol, value format, source of definition and value list, if a ConceptDescription with this ID is loaded;
- buttons to open the ConceptDescription or the target of a model reference in the explorer;
- every element in the loaded files that uses the same semantic ID.
 
**Open externally** uses these defaults, which can be changed under Settings:
 
| Identifier | Default target |
|---|---|
| `http(s)://…` | Opened directly |
| ECLASS IRDI (`0173-1…`) | `https://eclass-cdp.com/xmlapi/v1/{kind}/{id}`, where `{kind}` is `classes`, `properties`, `units` or `values` depending on the IRDI, and `{id}` is the URL-encoded IRDI (`#` → `%23`) |
| IEC CDD IRDI (`0112/…`) | Web search for the IRDI |
| Other (URN, free text) | Web search for the identifier |
 
Model references (e.g. in ReferenceElement, RelationshipElement or `derivedFrom`) are resolved through the key chain within the loaded files.
 
---
 
## Technical notes
 
- **Single HTML file** without a build step and without external JavaScript libraries.
- **AASX unpacking** with an own ZIP reader and the browser's built-in `DecompressionStream('deflate-raw')`. Supplementary files are provided as `blob:` URLs.
- **XML parsing** with the browser's `DOMParser`, matched by local element names so that namespace prefixes do not matter.
- **Normalization:** V2 and V3, JSON and XML are converted to one internal model, so both views work the same for every format.
- **Large files:** the tree only renders expanded nodes; tables show up to 500 rows, search up to 300 hits.
- **Privacy:** all processing happens locally in the browser. Only the fonts (Google Fonts) are loaded from a public server. Settings and language are stored in the browser's local storage.
- **Browser requirements:** a current browser with `DecompressionStream` support (Chrome/Edge 103+, Firefox 113+, Safari 16.4+).
 
---
 
## Known limitations
 
- **No editing or export:** the app only displays AAS. Use a tool such as AASX Package Explorer to edit.
- **Loading from a URL or AAS server** (e.g. BaSyx) is not available: inside claude.ai the page runs in a sandbox that blocks requests to other servers.
- **Opening supplementary files:** pictures from AASX packages are shown. Whether PDFs and other files open from a link depends on the environment; inside claude.ai downloads are blocked.
- **Catalogue fields** depend on the idShorts of the IDTA templates. Files with other names show fewer facts in the catalogue; all data remains visible in the explorer and in the data sheet tables.
- **IEC CDD IRDIs** have no stable direct URL; by default they lead to a web search.
- **ECLASS resolver:** whether entries can be retrieved from the ECLASS platform depends on ECLASS and its license terms.
- **V1 files** (AAS metamodel 1.0) are not explicitly supported.
- **No validation:** the app shows files as they are and does not check them against the metamodel constraints.
 
---
 
## Legal notes and license
 
### Disclaimer
 
AAS-Viewer is provided "as is", without warranty of any kind, express or implied, including fitness for a particular purpose. Use is at your own risk. To the extent permitted by law, the authors accept no liability for damage resulting from its use.
 
The display is generated automatically from the loaded files and may be incomplete or wrong. The original files and the manufacturer's official documentation are authoritative.
 
**Open externally** sends the clicked identifier to a third-party service (e.g. ECLASS or a search engine).
 
AAS files, pictures, logos and documents belong to their authors and remain subject to their terms. The sample data shown at start (manufacturers, products, identifiers under example.com) is fictitious and included for demonstration only.
 
Asset Administration Shell submodel templates are published by the Industrial Digital Twin Association (IDTA). ECLASS is a trademark of ECLASS e.V. All other names and trademarks belong to their owners. AAS-Viewer is an independent tool, not affiliated with or endorsed by any of these organisations. The ARENA2036 name and logo belong to ARENA2036 e.V.
 
### License
 
```
AAS-Viewer – Viewer für Verwaltungsschalen (AASX, JSON, XML)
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
 
Files viewed with AAS-Viewer are not covered by the GPL and keep their own terms.
 
### Third-party components
 
| Component | License |
|---|---|
| Inter typeface | SIL Open Font License 1.1 |
| Space Grotesk typeface | SIL Open Font License 1.1 |
| ARENA2036 logo, © ARENA2036 e.V. | Not covered by the GPL. Redistributing a changed version with the logo may require ARENA2036 e.V.'s permission. |
 
