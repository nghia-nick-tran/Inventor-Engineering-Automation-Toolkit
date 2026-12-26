# Inventor Engineering Automation Toolkit

**Ngoc Nghia Tran** | CAD-Automatisierung · Autodesk Inventor API · iLogic · VB.NET

## Projektübersicht

Eine Sammlung von fünf iLogic-Regeln für Autodesk Inventor, die wiederkehrende Aufgaben im mechanischen Konstruktionsprozess automatisieren. Die Regeln greifen über die Inventor API auf CAD-Dokumente, Baugruppenstrukturen, Eigenschaften und Zeichnungsobjekte zu. Dialoge auf Basis von Windows Forms ermöglichen eine gezielte Auswahl und Kontrolle der Bearbeitungsschritte.

Ziel ist es, manuelle Routinearbeiten zu reduzieren, die Konsistenz von CAD-Daten zu verbessern und die technische Dokumentation effizienter zu erstellen.

## Funktionsübersicht

| Funktion | Anwendung und Nutzen | Quellcode |
|---|---|---|
| **Hierarchische Teilenummerierung** | Automatische Vergabe von Teilenummern anhand eines Projektpräfixes und der Baugruppenstruktur; Vorschau, manuelle Korrektur und Ausschluss von Bibliotheksteilen. | [Code ansehen](src/01_Part_Numbering.iLogicVb) |
| **Excel-Bildexport** | Auswahl von Baugruppen und Einzelteilen über Vorschaubilder, hierarchisch strukturierter Export von Teilenummern und CAD-Bildern nach Excel; einstellbare Ansicht und Hintergrundfarbe. | [Code ansehen](src/02_Excel_Image_Export.iLogicVb) |
| **Werkstoff- und Oberflächendaten** | Übersicht von Bauteilen mit Vorschaubildern und zentraler Zuweisung von Werkstoff und Oberflächenangaben, einzeln oder gesammelt; vordefinierte Auswahllisten. | [Code ansehen](src/03_Material_Management.iLogicVb) |
| **Zeichnungsblattverwaltung** | Visuelle Gesamtübersicht mehrseitiger Zeichnungen mit Blattnamen, Vorschaubildern und referenzierten Modellen; gezieltes Löschen ausgewählter Blätter nach Bestätigung. | [Code ansehen](src/04_Drawing_Sheet_Manager.iLogicVb) |
| **Automatische Bemaßung** | Erstellung linearer Maße, Bohrungs-, Gewinde- und Radiusangaben mit einstellbaren Bemaßungsoptionen für aktive Blätter, alle Blätter oder ausgewählte Ansichten. | [Code ansehen](src/05_Automatic_Dimensioning.iLogicVb) |

## Einblicke in die Anwendung

### Toolkit-Übersicht

<img src="docs/images/toolkit-overview.webp" alt="iLogic-Werkzeugleiste für Part, Assembly, Drawing und All File" width="260">

Die Funktionen sind nach Dokumenttyp organisiert. Nachfolgend werden die fünf im Repository enthaltenen Regeln anhand von Aufnahmen aus Autodesk Inventor demonstriert.

### 1. Hierarchische Teilenummerierung

![Vorschau der hierarchischen Teilenummerierung in Inventor](docs/images/part-numbering.png)

**Anwendung:** Projektpräfix festlegen, automatisch errechnete Teilenummern in der Baugruppenstruktur prüfen und bei Bedarf individuell anpassen.  
[Quellcode ansehen](src/01_Part_Numbering.iLogicVb)

### 2. Excel-Bildexport

| Auswahl der Bauteile in Inventor | Ergebnis in Microsoft Excel |
|---|---|
| ![Interaktive Auswahl von Baugruppen und Bauteilen](docs/images/excel-selection.png) | ![Exportierte Teilenummern und CAD-Bilder in Excel](docs/images/excel-result.png) |

**Anwendung:** Relevante Baugruppen und Einzelteile visuell auswählen und eine strukturierte Excel-Übersicht mit Teilenummern und Bildern erzeugen.  
[Quellcode ansehen](src/02_Excel_Image_Export.iLogicVb)

### 3. Werkstoff- und Oberflächendaten

![Werkstoff- und Oberflächendialog mit zentralen Auswahllisten](docs/images/material-management.png)

**Anwendung:** Werkstoff- und Oberflächenangaben über eine zentrale Tabelle pro Bauteil auswählen und gesammelt zuweisen.  
[Quellcode ansehen](src/03_Material_Management.iLogicVb)

### 4. Zeichnungsblattverwaltung

![Übersicht mehrerer Zeichnungsblätter mit Vorschaubildern](docs/images/drawing-sheets.png)

**Anwendung:** Zeichnungsblätter anhand ihrer Vorschau und Referenzen erkennen, auswählen und kontrolliert löschen.  
[Quellcode ansehen](src/04_Drawing_Sheet_Manager.iLogicVb)

### 5. Automatische Bemaßung

| Vor der automatischen Bemaßung | Nach der automatischen Bemaßung |
|---|---|
| ![Zeichnungsansicht ohne Maße](docs/images/dimensioning-before.png) | ![Zeichnungsansicht mit automatisch erzeugten Maßen](docs/images/dimensioning-after.png) |

**Anwendung:** Zeichnungsansichten automatisiert mit auswählbaren Maßarten versehen. Die erzeugten Maße lassen sich anschließend fachlich prüfen und bei Bedarf ergänzen.  
[Quellcode ansehen](src/05_Automatic_Dimensioning.iLogicVb)

## Technische Umsetzung

- Autodesk Inventor API: Zugriff auf Dokumente, ComponentOccurrences, iProperties, Zeichnungsblätter, Zeichnungsansichten und Geometrie
- iLogic / VB.NET: Regelbasierte Automatisierungslogik
- Windows Forms: interaktive Eingabedialoge, Tabellen und Vorschauen
- Excel COM-Automatisierung: strukturierter Export in eine XLSX-Datei
- Rekursive Traversierung von Baugruppen und Unterbaugruppen

## Voraussetzungen

Autodesk Inventor unter Windows mit iLogic sowie Microsoft Excel (für den Bildexport). Die Regeln sind für die Ausführung innerhalb von Inventor vorgesehen, nicht als eigenständige Anwendungen. Die Kompatibilität ist für die jeweils verwendete Inventor-Version zu prüfen.

## Hinweise zur Nutzung

Die Quelltexte können direkt im Repository gelesen werden; ein Download oder die Ausführung ist zur Beurteilung des Portfolioprojekts nicht erforderlich. Zum Testen ausschließlich Kopien geeigneter Demo-CAD-Dateien verwenden.

- Die Teilenummerierung ändert die **iProperty Part Number**, nicht den physischen Dateinamen.
- Der Bildexport erzeugt eine Excel-Datei mit Teilenummern und Bildern; er ist keine vollständige Stückliste mit Mengen oder Rohteilklassifizierung.
- Der Werkstoffdialog kann einen fehlenden Werkstoff auf Basis von „Generic“ anlegen. Die physikalischen Materialkennwerte müssen vor einer technischen Nutzung separat geprüft werden.
- Die Blattverwaltung und die automatische Bemaßung können vorhandene Zeichnungsinhalte löschen. Änderungen vor dem Speichern kontrollieren.
- Automatisch erzeugte Maße sind vor einer Zeichnungsfreigabe fachlich zu kontrollieren.

## Demonstration

Die Videodemonstration zeigt die fünf Funktionen direkt in Autodesk Inventor.

**[Funktionsdemonstration ansehen (YouTube)](https://www.youtube.com/watch?v=MuuPI12IpWc)**
