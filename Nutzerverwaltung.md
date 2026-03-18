
### Oberfläche der Benutzerverwaltung
Diese Oberfläche kann nur ereicht werden wenn man Administrator ist.

![Nutzeroberfläche Benutzerverwaltung](https://github.com/NachtsternBuild/essen-seite/blob/main/doc/assets/admin_user_managment.png)

Dort finden sich folgende Elemente wieder:
- Zeile mit `Name` , `Passwort`, `Zusatzinfos` und einer Checkbox für Administratoren Rechte und einen grünen Button mit `Hinzufügen` 
    - `Name`: geben Sie den gewünschten Nutzernamen ein
    - `Passwort`: Geben Sie das gewünschte Nutzerpasswort ein
    - `Zusatzinfos`: Hier können Sie für alle sichtbare Zusatzinformationen einfügen (z.B. Büro Nummer oder was auch immer)
    - Die Checkbox dient dazu, dass dem Nutzer Administratoren Rechte gegeben werden können
- Darunter befinden sich alle Nutzer (mit Zusatzinformationen) und deren Rechte aufgelistet. Zusätzlich ein Button um den Nutzer zu löschen (**Hinweis:** Das Löschen von Administratoren ist nur durch den Superuser möglich) 

### Passwortvergabe
- Bei der Einrichtung eines Nutzers legt der Administrator oder der Superuser für diesen ein Passwort fest (*Wunschpasswörter müssen dem Administrator mitgeteilt werden*)
- Das Ändern des Passwortes nachträglich ist nur durch den Superuser möglich.

### Zusatzinformationen
- Diese können nur bei der Erstellung festgelegt werden (Im Notfall kann der Superuser diese Informationen ändern)
