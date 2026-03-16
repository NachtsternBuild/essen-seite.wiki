Die Essensplanung erfolgt direkt in der Wochenübersicht.
Dort sind unter jedem Tag ist die Speisekarte und die mit den Menüs mit den Menünummern aufgelistet.
Darunter befinden sich Anzahl wie oft ein Menü bestellt wurde in einem roten Rahmen.
Darunter befinden sich die Bestellungen. D.h. hier werden die Nutzer die an dem Tag etwas bestellt haben mit der Menünummer aufgelistet.

![Übersicht Tagesplan](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/layout_day_user.png)

### Besonderheiten
#### Geänderte Menüs

![Geänderte Menüs](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/menu_list_orders_user.png)

Ändert ein Nutzer in der aktuellen Woche sein Bestellungen, wird die Änderung mit einem gelben Rahmen und der Kennzeichnung `(geändert)` markiert.

#### Essen hinzufügen

![Essen hinzufügen](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/menu_list_orders_user.png)

Für Administratoren gibt es eine zusätzliche Zeile wo `Nr.`, `Gericht`, `Preis` und ein grüner Button mit einem Plus sich befindet.
Hier können neue Speisen hinzugefügt oder entfernt. Dabei darf die Nummer selbst gewählt werden, ebenso der Name und der Preis.

- `Nr.`: Nur Zahlen ohne irgendwelche Sonderzeichen, wie (`+`, `%`, `!` usw.)
- `Gericht`: Hier darf alles mögliche stehen.
- `Preis`: Nur Zahlen, Trennung durch Komma oder Punkt. Keine Sonderzeichen wie `€`, `$` usw. Diese werden automatisch ergänzt.


#### Löschen von Bestellungen

![Essen entfernen](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/menu_list_orders_user.png)

Um eine Essen oder Bestellungen zu löschen befindet sich bei Bestellungen vor dieser ein rotes `x` und bei den Essen nach diesen ein rotes `x`


## Ein Essen bestellen

Ganz unten auf der Website befindet sich dieser blaue Kasten:

![Essen bestellen](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/menu_list_orders_user.png) 

Zusehen ist für wen das Essen bestellt wird und danach die Felder für die Bestellung.
In den Auswahlfeldern kann man den Wochentag auswählen an dem man bestellen möchte und in das nächste Feld gibt man die Nummer des Menüs ein (Symbole wie `#` weglassen) und clickt dann auf den Button Bestellen.

- **Hinweise:** In der aktuellen Woche ist das bestellen nur an dem Tag bis 8.30 Uhr möglich, ab dann nicht mehr.


## Woche abschließen

Unter den Bestellungen (Planungswoche) befindet sich als Administratoren ein zusätzliche Button der dafür sorgt, dass die Woche abgeschlossen wird.

![Woche schließen](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/menu_list_orders_user.png) 

Durch das abschließen der Woche entsteht eine neue leere Woche in der Planung und die Daten werden in die aktuelle Woche verschoben. Die Daten, die in der aktuellen Woche waren, werden dann in die Vorwoche verschoben, wobei diese nicht mehr geändert werden können.