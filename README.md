# EP 01
## Beispiel 1 Monitoring soziale Stadtentwicklung
 
Diese Karte stellt statistische Werte flächenbezogen dar und macht räumliche Unterschiede auf einen Blick sichtbar. Die abgestufte Farbgebung ermöglicht das erkennen und Vergleichen von Gebieten mit ähnlichen Eigenschaften. Hier zeigt die Karte, wie unterschiedlich die soziale Situation innerhalb Berlins verteilt ist. 

Die Werte werden jeweils einer gesamten Fläche zugeordnet. Innerhalb eines Planungsraums können sich die sozialen Verhältnisse unterscheiden. Kleinräumige Unterschiede werden dadurch nicht sichtbar. Auch die Größe der Flächen hat Einfluss auf die visuelle Wirkung, das bedeutet: Große Planungsräume nehmen mehr Platz ein als kleine, obwohl sie nicht zwangsläufig mehr Einwohner umfassen.

![Monitoring soziale Stadtentwicklung](https://github.com/Berger196/GIS/blob/main/Karte%202025_L.%20Berger.png?raw=true)

Grundlage der Karte sind die Daten des Monitorings Soziale Stadtentwicklung Berlin 2025 der Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen. Die Planungsräume wurden nach ihrer Statusklasse in vier Kategorien eingeteilt. Die insgesamt 535 Planungsräume verteilen sich auf 86 mit hohem, 356 mit mittlerem, 43 mit niedrigem und 50 mit sehr niedrigem Status.

# EP 01
## Beispiel 2 Lebensweltlich orientierte Räume

Darstellung der Bevölkerungsstatistik in vier Karten abhänging von der gewählten Bezugsgröße, sowie von der gewählten statistischen Klassifikationsmethode.
Quantile: Verteilen die Einheiten gleichmäßig auf die Klassen. Dadurch können kleine relative Unterschiede auffallen aber die räumliche Verteilung könnte etwas verzerrt wirken.
Gleiche Intervalle: Teilen den Wertebereich in gleich große Abschnitte. Dies hebt Extremwerte hervor aber führt bei einer ungleicher Datenverteilung dazu, dass viele Flächen in einer Farbklasse landen.
Jenks (Natural Breaks): Verteilt Klassen auf natürliche Gruppierungen innerhalb der Daten. Damit werden die Abweichungen innerhalb der Klassen minimiert und Unterschiede zwischen den Klassen maximiert.

![Lebensweltlich orientierte Räume](https://github.com/Berger196/GIS/blob/main/Berlin_LOR_bev19.png?raw=true)

Grundlage der Karte sind die Daten der Bevölkerungsstatistik des Amts für Statistik Berlin-Brandenburg (Stand: 01.01.2019) auf Ebene der Lebensweltlich orientierten Räume (LOR). Die Zusammenstellung vergleicht vier Karten mit einheitlichen fünf Kategorien zur Bevölkerungsverteilung in Berlin. 

# EP 02
## Georeferenzierung & Digitalisierung über Passpunkte

Die Georeferenzierung mithilfe von Passpunkten ermöglicht es, historische Kartenwerke in moderne Geoinformationssysteme einzupassen und räumlich auszuwerten. Es müssen unveränderliche Bezugspunkte (z.B. historische Kirchen) ausgewählt werden, um das historische Stadtbild direkt mit aktuellen Luft- und Satellitenbildern vergleichen zu können. Anschließend können historische Sachdaten strukturiert in Datenbanken erfasst & dargestellt werden.
Diese Methode ist mit einem hohen manuellen Arbeitsaufwand verbunden. Die Einpassgenauigkeit ist Abhängig von der Anzahl und gleichmäßigen Verteilung der Passpunkte. Bei sehr alten Daten, wie in diesem Beispiel, können Kriegszerstörungen und städtebaulicher Fortschritt das eindeutige Finden historischer Punkte in der aktuellen Karte erschweren.
Für das Datenbankchema wurden fünf ausgewählte Kirchen in Berlin digitalisiert und in der Attributtabelle mit ihren Eigenschaften erfasst.

![Passpunkte](https://github.com/Berger196/GIS/blob/main/Passpunkte.png?raw=true)

Als Ausgangsmaterial dient eine historische Karte von Berlin aus dem Jahr 1833 (David Rumsey Historical Map Collection), sowie ein modernes Luftbild (Google Satellite) im Bereich von Berlin-Mitte. Als Unterstützung, zum besseren Auffinden von Passpunkten, wurde zusätzlich Google Labels verwendet. 

# EP 03
## Beispiel 1 Standortanalyse
Mögliche Standorte für ein Freiluftkino in Berlin

Standortanalysen mithilfe von Q-GIS ermöglichen es, verschiedene räumliche Kriterien miteinander zu kombinieren und geeignete Flächen für eine bestimmte Nutzung zu ermitteln. Durch das Verschneiden positiver Faktoren und negativer Zonen lässt sich das Suchfeld objektiv und nachvollziehbar eingrenzen.
Zu berücksichtigen ist: Die Aussagekraft hängt von der Auswahl & Gewichtung der Faktoren ab. Werden Anforderungen zu streng festgelegt, könnten potenziell geeignete Flächen ausgeschlossen werden. Außerdem ist eine Fläche, die alle untersuchten Faktoren erfüllt, nicht automatisch für das Vorhaben geeignet oder verfügbar. Das müsste im Anschluss noch geprüft werden.

![Freiluftkino](https://github.com/Berger196/GIS/blob/main/Freillichtkinos_Berger.png?raw=true)

Ziel der Analyse war es, potenziell geeignete Flächen für ein Freiluftkino im Berliner Stadtgebiet zu ermitteln. Dafür wurden mehrere ausgewählte Standortfaktoren in QGIS miteinander kombiniert. Flächen, die diese Anforderungen erfüllen, wurden als potenzielle Standorte hervorgehoben, da eine abschließende Verfügbarkeit dieser Flächen nicht geprüft ist. 
Als Datengrundlage dienten OpenStreetMap-Daten, Open Data Berlin und GeoBasis-DE. Die räumlichen Informationen bilden die Grundlage für die Standortanalyse in QGIS, bei der verschiedene Abstandsvorgaben und Mindestflächengrößen berücksichtigt & kombiniert wurden.

# EP 03
## Beispiel 2 Standortanalyse mit Geländemodell
Überarbeitung mögliche Standorte für ein Freiluftkino in Berlin

Die Analyse aus dem ersten Beispiel ermöglicht eine schnelle, transparente Filtermethode auf Basis von Vektordaten, jedoch werden Geländeeigenschaften nicht berücksichtigt. Flächen, die alle Abstands- und Größenvorgaben erfüllen, könnten in der Realität wegen zu starker Hangneigung für ein Freiluftkino unbrauchbar sein. Die zusätzliche Auswertung des Geländemodells macht das Ergebnis deutlich genauer. Es werden steile Böschungen oder Hanglagen ausgeschlossen, um Fehlplanungen zu vermeiden.

![Standortanalyse](https://github.com/Berger196/GIS/blob/main/Freiluftkinos_DGM_Berger.png?raw=true)

Ergebnis: die dargestellten potenziellen Flächen sind deutlich ausgedünnt. Berlin ist zum Großteil relativ eben, dennoch werden durch das Einbinden des Geländemodells einige Flächen herausgefiltert.
