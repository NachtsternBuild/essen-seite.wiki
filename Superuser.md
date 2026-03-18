Der Superuser ist ein Administrator mit zusätzlichen Rechten und Aufgaben. Der Superuser hat nur die Aufgabe sich um die Verwaltung der Nutzer (Passwort zurücksetzen, Nutzer löschen, Nutzer erstellen) zu kümmern und die Wartungsarbeiten anzukündigen. Für weitere Aufgaben (die sich um die Essensplanung drehen oder Bestellungen) sollen Administratoren eingesetzt werden.

## Einrichtung

Der Superuser ist der erste Account den man nach der Installation und dem Setup anlegt. Dies muss von der `Pocketbase` Oberfläche erfolgen.

### 1. Collections Anlegen

Erstellen Sie dort in der Datenbank die Collections `meals_data` und `users`.

1. Klicken Sie auf `+ New Collection`
2. Benennen Sie die Collections `meals_data` und `users`
3. Geben Sie den Collections folgende Felder unter `Fields` mit:
    1. `meals_data`:
        - `content` mit dem Typ `JSON`
    2. `users`:
        - `name` mit dem Typ `Text`
        - `is_admin` mit dem Typ `boolean`
        - `is_superuser` mit dem Typ `boolean`
        - `token_hash` mit dem Typ `Text`
    3. Lassen Sie alle anderen Felder die vorgegeben sind existieren und verändern Sie diese nicht.
4. Wechseln Sie zu `API Rules`
5. Klicken Sie bei allen Regeln auf das Schloss, sodass danach ein geschlossenes Schloss sichtbar ist und `Set Superusers only` dort steht.
6. Speichern Sie die Änderungen

### 2. Superuser Anlegen

1. Navigieren Sie in die Collection `users`
2. Klicken Sie auf `+ New Record` 
3. Tragen Sie jetzt die Informationen für den Superuser ein:
    1. `name` vergeben Sie den Namen für den Superuser (z.B. `root`)
    2. Setzen Sie die Schalter für `is_admin` und `is_superuser` auf Aktiv.
    3. Generieren Sie die den `sha256` Wert ihres gewünschten Passwortes für den Superuser.
4. Speichern Sie die Änderungen
5. Testen Sie auf der von der normalen Weboberfläche ob die Superuser Anmeldung funktioniert.

Es sollte ungefähr so aussehen:

![Superuser Login](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/superuser_login.png)

## Superuser Aufgaben

1. Initiale Erstellung von Nutzern usw.
2. Verwaltung von Nutzern, d.h.
	- Löschen von Nutzern 
	- das Zurücksetzen des Passwortes
	- Ändern von Zusatzinformationen
	- Ändern von Nutzerberechtigungen
	- das Anlegen von Nutzern
3. Einleitung und Steuerung der Information zu Wartungsarbeiten

**Hinweis:** Der Superuser hat die Rechte die jeder Administrator auch besitzt. Das Erstellen oder Löschen von Essen, Nutzerbestellungen, ebenso das Beenden der Wochenplanung sollte niemals durch den Superuser passieren.


#### Superuser Interface

![Superuser Interface](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/superuser_managment.png)

Im Superuser Interface befindet sich zusätzlich:
- die Wartungssystemsteuerung
- das Zurücksetzen von Passwörtern
- das Ändern der Zusatzinformationen
- das Ändern von Nutzerrechten

#### Passwörter zurücksetzen
Suchen Sie den gewünschten Nutzer in der Liste und klicken Sie auf `Token Reset`
Danach erscheint ein Fenster wo Sie das neue Passwort eingeben können.

#### Zusatzinformationen ändern
Suchen Sie den gewünschten Nutzer und dessen Zusatzinformationen und klicken Sie hinter der Information in auf das blau eingerahmte `Ändern`.

#### Nutzerberechtigungen ändern
Der Superuser ist dazu berechtigt die Berechtigungen von anderen Nutzern zu ändern.
- Er kann keine anderen Nutzer zu Superusern machen
- Er kann Administratoren zu normalen Nutzern machen
- Er kann normale Nutzer zu Administratoren machen

Dies macht der Superuser indem er die Checkbox bei den gewüschten Nutzern an oder abwählt. 
- Angewählt bedeutet Administrator
- Abgewählt bedeutet normaler Nutzer


#### Wartungarbeiten

![Wartungssystemsteuerung](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/maintenance_setup.png)

Wählen Sie hier das Datum und die Uhrzeit wann die Wartungsarbeiten stattfinden sollen aus und tragen Sie die Dauer der Wartungsarbeiten ein und starten Sie die Wartung. 
Danach sollte Sie als Superuser den sehen dann der Status der Steuerung auf Aktiv gewechselt und diesen Banner:

![Wartungsarbeiten Banner su](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/maintenance_overview.png)

Für alle Anderen User ist dann dies hier zu sehen: 

![Wartungsarbeiten Banner](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/maintenance_normal_user.png)