# Anforderungsbeschreibung: Imkerei- und Honigproduktionsverwaltung

Für einen Imkerverein soll eine Datenbank zur Verwaltung von Imkern, Bienenstöcken, Bienenständen, Königinnen, Kontrollen, Behandlungsmitteln, und Honigchargen erstellt werden um die Verwaltung zu vereinfachen.

Ein Imker hat eine eindeutige ID und wird mit Vorname, Nachname, Telefonnummer, Startjahr sowie optional einer E-Mail-Adresse im System gespeichert. Imker mit einer speziellen Prüfung haben den Titel Gesundheitswart und werden zusätzlich mit Ausweisnummer und Zertifizierungsjahr erfasst. Diese arbeiten eng mit lokalen Tierärzten zusammen und überwachen Bienenvölker im Bezirk, um Krankheiten vorzubeugen und Ausbrüche von Krankheiten wie z.B. der amerikanischen Faulbrut früh zu erkennen und dementsprechend zu handeln.

Bienenstände werden eindeutig durch Region und Standcode identifiziert. Zudem muss die Bezeichnung, maximale Kapazität an Stellplätzen und die Koordinaten (Breitengrad, Längengrad und Höhenmeter) gespeichert werden und optional die Pflanzenarten in der Umgebung. Jeder Bienenstand steht unter der Verantwortung eines Imkers, wobei ein Imker beliebig viele Stände haben kann.

Auf jedem Bienenstand können beliebig viele Bienenstöcke stehen. Jeder Bienenstock steht auf genau einem Bienenstand, wird über diesen zusammen mit der Stocknummer eindeutig identifiziert und mit Aufstelldatum sowie Beutentyp gespeichert.

Bienenstöcke sind entweder Wirtschaftsstöcke (Honigproduktion) mit Anzahl der Honigräume und einem Zielertrag in kg oder ein Ablegerstock mit einem Benutzungszweck und Wabenanzahl.

Ein Bienenstock beinhaltet höchstens eine Königin und jede Königin ist höchstens einem Bienenstock zugewiesen. Bei einer Zuweisung der Königin wird das Einsetzdatum festgehalten. Königinnen werden durch eine ID identifiziert und haben eine Rasse, Schlupfdatum und eine Farbmarkierung.

Periodisch werden Kontrollen an Bienenstöcken durchgeführt, um Krankheiten und den generellen Status des Volkes zu überprüfen. Jede Kontrolle hat eine eindeutige ID, Kontrolldatum, Brutzustand sowie optional eine Bemerkung, betrifft einen Bienenstock, wird von einem Imker durchgeführt und kann optional von einem Gesundheitswart begleitet werden. Im Rahmen einer Kontrolle können beliebig viele Behandlungsmittel unter Angabe der Dosierung in ml benutzt werden. Ein Behandlungsmittel kann bei beliebig vielen Kontrollen zum Einsatz kommen.

Behandlungsmittel werden über einen Code identifiziert und durch Bezeichnung, Wartezeit in Tagen sowie die Angabe, ob es amtlich pflichtig ist, beschrieben.

Honigchargen werden eindeutig durch Erntejahr und Chargennummer identifiziert, von einem Imker geerntet und zusätzlich mit einem Erntedatum, Honigsorte, Wassergehalt gespeichert. Eine Honigcharge besteht aus Honig von mindestens einem Wirtschaftsstock, wobei bei jedem Wirtschaftsstock die Honigmenge in kg separat erfasst wird.

Zusätzlich gelten folgende Regeln:
- Die Anzahl der Bienenstöcke auf einem Bienenstand darf die maximale Kapazität nicht überschreiten.
- Wird bei einer Kontrolle ein amtlich pflichtiges Behandlungsmittel verabreicht, muss der durchführende Imker ein Gesundheitswart sein.
- Es darf kein Honig aus einem Wirtschaftsstock entnommen werden, falls zuvor an diesem Stock ein angewendetes Behandlungsmittel verabreicht wurde und die Wartezeit zwischen Kontrolldatum und Erntedatum noch nicht abgelaufen ist.
- Das Schlupfdatum der Königin muss vor dem Einsetzdatum sein
- Das Erntedatum einer Honigcharge muss in das angegebene Erntejahr fallen
