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

Videolinks werden nach Bereitstellung der Funktionsdemonstrationen ergänzt.
