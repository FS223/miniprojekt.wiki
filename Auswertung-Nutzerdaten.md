# Mini-Pflichtenheft: Auswertung Nutzerdaten

## 1. Einleitung, Problemstellung und Anforderungen
### Einleitung:
Das vorliegende Pflichtenheft bildet die Grundlage für die Entwicklung einer umfassenden Softwarelösung zur Verwaltung von Kunden, Kursen und Analysedaten für die Studios des Fitnessunternehmens "KraftKlub". Mit insgesamt vier Standorten und einem Mitarbeiterstamm von über 50 Personen ist KraftKlub ein etablierter Anbieter im Bereich Fitness und Gesundheit.

Die Notwendigkeit einer maßgeschneiderten Softwarelösung ergibt sich aus den wachsenden Anforderungen an effiziente Prozesse in der Kundenverwaltung, Kursorganisation und Datenanalyse. Die neue Software soll eine nahtlose Integration dieser Funktionen ermöglichen und den Studios von KraftKlub dabei helfen, ihre Dienstleistungen optimal zu verwalten und zu verbessern.

Im Rahmen dieses Pflichtenhefts werden die Anforderungen und Spezifikationen für die geplante Software detailliert beschrieben. Dabei werden die Bedürfnisse der einzelnen Standorte von KraftKlub sowie die Anforderungen der Mitarbeiter berücksichtigt, um eine praxisnahe und effektive Lösung zu gewährleisten.

Die erfolgreiche Umsetzung dieses Projekts wird nicht nur die täglichen Arbeitsabläufe der Studios optimieren, sondern auch die Zufriedenheit der Kunden steigern und die Wettbewerbsfähigkeit von KraftKlub weiter stärken.
### Problemstellung:
KraftKlub betreibt vier Standorte mit einem großen Kundenstamm und einem vielfältigen Kursangebot. Die Verwaltung und Analyse der Kundeninformationen, Kursbuchungen und Leistungsdaten gestaltet sich aufgrund der Menge an Daten und der Komplexität der Prozesse als herausfordernd. Derzeitige manuelle Methoden und fragmentierte Systeme führen zu ineffizienten Arbeitsabläufen, ungenauen Analysen und einem erhöhten Risiko von Datenverlusten oder -fehlern.

Die Softwarelösung muss daher in der Lage sein, diese Herausforderungen zu bewältigen, indem sie eine integrierte Plattform für die Kundenverwaltung, Kursorganisation und Datenanalyse bietet. Sie muss eine benutzerfreundliche Oberfläche bieten, die es den Mitarbeitern ermöglicht, schnell auf relevante Informationen zuzugreifen und Aktionen durchzuführen. Gleichzeitig müssen leistungsstarke Analysetools implementiert werden, um detaillierte Einblicke in Kundenpräferenzen, Kursauslastung und betriebliche Leistung zu ermöglichen.

Die Entwicklung einer solchen Software erfordert eine gründliche Analyse der Anforderungen, eine klare Definition der Funktionalitäten und eine sorgfältige Implementierung, um sicherzustellen, dass sie den Bedürfnissen von KraftKlub gerecht wird und gleichzeitig skalierbar und zukunftssicher ist.

### Anforderungen der Kunden an uns
Als Fitnessstudio KraftKlub sind wir auf der Suche nach einer maßgeschneiderten Softwarelösung, die es unseren Kunden ermöglicht, ihre Fitnessziele effektiv zu verfolgen und ihre Trainingsergebnisse zu optimieren. Wir benötigen eine Plattform, die es den Mitgliedern leicht macht, ihre persönlichen Daten wie Gewicht, Muskelmasse und BMI einzugeben und ihren Fortschritt über die Zeit zu verfolgen. Die Software sollte zudem eine übersichtliche Darstellung der Kursangebote und -zeiten bieten, damit die Mitglieder ihre Trainingsplanung optimal gestalten können.

Wir erwarten von der Software auch eine Analysefunktion, die es uns ermöglicht, die Auslastung unserer Studios zu überwachen und Stoßzeiten zu identifizieren. Darüber hinaus benötigen wir eine detaillierte Mitgliedschaftsanalyse, um Einblicke in das Nutzerverhalten zu gewinnen und unsere Dienstleistungen entsprechend anzupassen.

Im Hinblick auf das Design der Benutzeroberfläche erwarten wir eine ansprechende und benutzerfreundliche Gestaltung, die es unseren Mitgliedern leicht macht, sich in der Software zu orientieren und die gewünschten Funktionen schnell zu finden.

### Anforderungen für die Auswertung der Nutzerdaten:
 - Übersicht mein Kurse (s)
 - Mein Gewicht im Verlauf (k)
 - Meine Muskelmasse im Verlauf (k)
 - Mein BMI im Verlauf (k)
 - Messdaten im Verlauf (k)
 - Farbliche Markierung in einem Kalender wann was Trainiert wurde (k)
 - Kursbelegung (m)
 - Membership Analyse (m)
 - Stoßzeiten Analyse (m)
 - Datenbankanbindung (m)
 - UI und Design Konzept (m)

## 2. Anwendungsfalldiagramm
![image](https://github.com/FS223/miniprojekt/assets/110029627/d236ef10-48a2-4598-af01-da581cc685eb)

## 3. Skizze der Benutzerführung
### 3.1 Skizze für die Studioübersicht
![image](https://github.com/FS223/miniprojekt/assets/110029627/5e2f60e5-fe5f-4dec-a6c5-1428e4139dc0)
### 3.2 Skizze für die Kundenübersicht
![image](https://github.com/FS223/miniprojekt/assets/110029627/8b14f875-9117-482e-bc11-3065f0b32ac0)

## 4. Testplan
**Testen der Kursbelegung**
1. Die Kurse sind Graphisch in einer Timeline dargestellt.
2. Durch Klicken auf einen Kurs erscheint ein Pop-up das mit 2 Buttons ausgestattet ist, "Kurs belegen" und "Abbrechen".
3. Beide Buttons müssen getestet werden und erfüllen ihre beschriebene Funktion.
4. Wurde der Kursbelegt soll dies Farblich angezeigt werden.
5. Volle Kurse sollen ebenfalls Farblich gekennzeichnet sein und sind nicht mehr buchbar.
6. Das Diagramm aktualisiert sich automatisch alle 15 Minuten.

**Testen der Membership Analyse**
1. Die gesamt Menge aller Memberships wird graphisch dargestellt und verglichen.
2. Der Graph ist nur einsehbar als Admin/Angestellter.
3. Durch bearbeiten der Datenbank soll getestet werden ob der Graph sich richtig aktualisiert.

**Testen der Stoßzeit Analyse** 
1. Es wird ein Balkendiagramm des heutigen und Vortages dargestellt.
2. Das heutige überschreibt das gestrige.
3. Der aktuelle Zeitpunkt wird durch eine gestrichelte Linie dargestellt.
4. Das Diagramm aktualisiert sich automatisch jede Stunde.
5. Es ist weder durch Kunden noch Angestellte bearbeitbar.

**Testen der Datenbankanbindung**
1. Studioübersicht laden.
2. Werte in der Datenbank ändern.
3. Neu laden und verifizieren das neue Datenübernommen wurden.
4. Wiederhole Schritt 2. und 3. für die Kundenansicht.

## 5. Darstellung des geplanten Systems
### Klassendiagramm/ERM:
[Hier fügst du das Klassendiagramm oder das Entity-Relationship-Modell ein, das die Struktur und Beziehungen der Systemkomponenten zeigt.]

### Schnittstellenbeschreibung:
[Hier beschreibst du die geplanten Schnittstellen und Methoden des Systems, die verwendet werden sollen, um auf die Funktionalitäten zuzugreifen.]

### Grobalgorithmus:
[Wenn nötig, füge hier den Grobalgorithmus der Kernalgorithmen als Pseudo-Code, PAP, Struktogramm oder Aktivitätsdiagramm ein.]

## 6. Organisatorisches und Technisches Umfeld
Unsere Software wird in C# entwickelt, einer leistungsstarken und vielseitigen Programmiersprache, die es uns ermöglicht, robuste und skalierbare Anwendungen zu erstellen. Wir setzen dabei auf das .NET 7-Framework, das uns eine umfassende Funktionalität bietet und die Entwicklung effizienter und wartbarer Code ermöglicht.

Für die Benutzeroberfläche verwenden wir das Windows Presentation Foundation (WPF), eine moderne Technologie, die es uns ermöglicht, ansprechende und benutzerfreundliche Oberflächen zu gestalten. Durch die Verwendung von WPF können wir eine Vielzahl von Funktionen implementieren, um die Benutzererfahrung zu verbessern und gleichzeitig eine hohe Leistung zu gewährleisten.

Als Datenbanklösung setzen wir PostgreSQL ein, eine leistungsstarke, Open-Source-Relationale Datenbank, die für ihre Zuverlässigkeit, Skalierbarkeit und Erweiterbarkeit bekannt ist. PostgreSQL bietet uns die Flexibilität, komplexe Datenstrukturen effizient zu verwalten und gleichzeitig die Integrität und Sicherheit unserer Daten zu gewährleisten.

Zur Visualisierung von Daten nutzen wir die LiveCharts.WPF-Bibliothek in der Version 0.9.7, die es uns ermöglicht, dynamische und interaktive Diagramme und Grafiken in unsere Anwendung zu integrieren. Diese Bibliothek bietet eine Vielzahl von Diagrammtypen und Anpassungsoptionen, um sicherzustellen, dass wir die Daten unserer Benutzer auf anschauliche Weise präsentieren können.

## 7. Qualitätsanforderungen
Unsere Softwareentwicklung richtet sich nach den Qualitätsanforderungen gemäß ISO/IEC 25010, wobei wir uns bewusst sind, dass wir die Sicherheit und Portabilität nicht prioritär behandeln. Im Folgenden sind die Hauptqualitätsanforderungen aufgeführt, die wir in unserer Entwicklung berücksichtigen:

**Funktionalität:**
Unsere Software soll die Bedürfnisse und Anforderungen der Benutzer vollständig erfüllen. Sie muss korrekt und vollständig funktionieren und alle spezifizierten Funktionen bereitstellen.

**Zuverlässigkeit:**
Die Software muss zuverlässig sein und unter definierten Bedingungen konsistente Ergebnisse liefern. Wir setzen auf eine umfassende Fehlererkennung und -behandlung, um die Stabilität und Verfügbarkeit der Anwendung sicherzustellen.

**Benutzbarkeit:**
Die Benutzerfreundlichkeit ist ein zentraler Aspekt unserer Software. Wir legen Wert darauf, dass die Benutzeroberfläche intuitiv und leicht verständlich ist, um eine effiziente Interaktion zu ermöglichen.

**Effizienz:**
Unsere Software soll Ressourcen effizient nutzen und angemessene Antwortzeiten bieten, um eine reibungslose Nutzung zu gewährleisten. Wir optimieren die Leistung der Anwendung und achten auf einen geringen Ressourcenverbrauch.

**Wartbarkeit:**
Wir legen großen Wert auf die Wartbarkeit unserer Software. Der Quellcode wird klar strukturiert und dokumentiert, um eine einfache Wartung und Weiterentwicklung zu ermöglichen. Wir setzen auf bewährte Entwurfsmuster und Coding-Standards, um die Lesbarkeit und Verständlichkeit des Codes sicherzustellen.

## 8. Abgrenzungen und Funktionsumfang
Unser Projekt konzentriert sich ausschließlich auf die Auswertung und Visualisierung von Daten im Zusammenhang mit den Studios, einschließlich der Besucherzeiten, Nutzerstammdaten und Fitnessdaten. Darüber hinaus sind wir für das Design und die Umsetzung des Templates für die Nutzerverwaltung, die Visualisierung der Studiodaten und die allgemeine Anwendungsübersicht verantwortlich. Jedoch fallen einige Aufgaben außerhalb unseres Zuständigkeitsbereichs. Dazu gehören die Hardware-Implementierung für Datenmessung, die Benutzerauthentifizierung, rechtliche und Datenschutzanforderungen sowie die Dokumentation und Schulung der Benutzer. Jedoch sind wir nicht für die Backend-Entwicklung, Datenanalyse und -verarbeitung verantwortlich. Durch die klare Definition dieser Abgrenzungen können wir sicherstellen, dass unser Team sich auf die Hauptziele des Projekts konzentriert und effizient arbeitet.

## 9. Abschätzung des zu bewältigenden Verarbeitungsaufwand

![Simple Software Development Plan (1)](https://github.com/FS223/miniprojekt/assets/110029627/f8acae88-342f-4e58-9c20-a958aa636012)

## 10. Anforderung an zukünftige Endnutzer
Unsere Software wird durch ein intuitives Design und klare Benennung der Funktionen gekennzeichnet sein, was die Bedienung besonders einfach macht. Die Anwendung erfordert keine umfangreichen Schulungen und bietet eine schnelle Einarbeitungszeit. Dank einer benutzerfreundlichen Oberfläche können Nutzer mühelos durch die Funktionen navigieren.